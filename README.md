This report analyzes the core source code of Claude Code's Agent section, aiming to quickly learn the structure and some technical details of industrial-grade MAS (Multi-Agent System). Notice: Please credit the source when reposting. Thank you!

[中文](./README.zh.md) | [English](./README.md)

---

# Claude Code Source Analysis

Reverse-engineering the Claude Code Agent architecture using nanobot as a reference.

## Table of Contents

- [Ch 00 — Global Flow Diagram](#ch-00--global-flow-diagram)
- [Ch 01 — Project Overview](#ch-01--project-overview)
- [Ch 02 — Tech Stack](#ch-02--tech-stack)
- [Ch 03 — Directory Structure](#ch-03--directory-structure)
- [Ch 04 — Startup Flow](#ch-04--startup-flow)
- [Ch 05 — LLM Streaming Call Details](#ch-05--llm-streaming-call-details)
- [Ch 06 — Tool Invocation System](#ch-06--tool-invocation-system)
- [Ch 07 — Streaming Execution Engine (disabled by default)](#ch-07--streaming-execution-engine-disabled-by-default)
- [Ch 08 — Thinking / Reasoning Mode](#ch-08--thinking--reasoning-mode)
- [Ch 09 — Task System](#ch-09--task-system)
- [Ch 10 — Skill System](#ch-10--skill-system)
- [Ch 11 — Compact: Conversation Compression](#ch-11--compact-conversation-compression)
- [Ch 12 — Memory System](#ch-12--memory-system)
- [Ch 13 — Context Management](#ch-13--context-management)
- [Ch 14 — Hooks Extension](#ch-14--hooks-extension)
- [Ch 15 — Sandbox & Permission System](#ch-15--sandbox--permission-system)
- [Ch 16 — MAS toward Harness Engineering](#ch-16--mas-toward-harness-engineering)
- [Ch 17 — MCP Integration](#ch-17--mcp-integration)
- [Ch 18 — Summary: Claude Code Architecture Overview](#ch-18--summary-claude-code-architecture-overview)

---

## Ch 00 — Global Flow Diagram

> Chapter references: [Ch04](#ch-04--startup-flow) · [Ch05](#ch-05--llm-streaming-call-details) · [Ch06](#ch-06--tool-invocation-system) · [Ch07](#ch-07--streaming-execution-engine-disabled-by-default) · [Ch08](#ch-08--thinking--reasoning-mode) · [Ch09](#ch-09--task-system) · [Ch10](#ch-10--skill-system) · [Ch11](#ch-11--compact-conversation-compression) · [Ch14](#ch-14--hooks-extension)

```text
① [Ch04] main.tsx starts
   ├─ Parallel prefetch: MDM enterprise policy / API Key / Feature Flags (~40ms, serial would take 135ms+)
   └─ Commander.js parses args, routes by subcommand → launchRepl() enters main REPL

② [Ch10] User input
   ├─ Slash commands (/commit, /review, etc.) → Skill execution
   └─ Regular input → proceeds to ③

③ [Ch05] QueryEngine.submitMessage()
   Initializes session state, wraps canUseTool to record denials → enters queryLoop()

↻ [Ch05] Agent Loop: queryLoop() main while(true) loop — calls LLM once per turn, executes tools and loops back

④ [Ch11] Compact pre-processing (runs every turn)
   ├─ Microcompaction → runs every turn; removes old-turn images, shrinks tool_result size
   ├─ Autocompact → triggered when context approaches limit
   │      ├─ First tries Session Memory Compaction → stores directly to Session Memory, fastest, no LLM call
   │      └─ Falls back to Traditional Compaction → forks subAgent for full summarization
   └─ blockingLimit exceeded (checked after Autocompact) → exit loop

⑤ [Ch05] Call LLM API, receive SSE streaming response
   ├─ text block → yield token-by-token to UI in real time
   ├─ [Ch08] thinking block → ThinkingConfig controls budget, ultrathink triggers max budget
   └─ tool_use block → input_json_delta assembled incrementally, block complete after content_block_stop
          ├─ Default path → push to toolUseBlocks[], batch-process after stream ends (step ⑦)
          └─ [Ch07] StreamingToolExecutor enabled → addTool() immediately, executes before stream ends (see ⑨)

⑥ Stream-end decision (based on toolUseBlocks.length, NOT stop_reason)
   ├─ toolUseBlocks empty → executePostSamplingHooks (fire-and-forget)
   │                       → [Ch14] Stop / SubagentStop Hooks → return 'completed' ✓ done
   ├─ Response truncated (shared recovery path)
   │      ├─ max_tokens: response exceeded single-turn output limit (default 32k)
   │      └─ model_context_window_exceeded: ④ blockingLimit / Reactive Compaction missed it mid-output
   │      Recovery: [disabled by default] retry with 64k limit → still over or flag off
   │               → inject hidden "please continue" prompt (up to 3 times)
   │      prompt_too_long: try context_collapse drain → try reactive compact → both fail → return 'prompt_too_long'
   └─ toolUseBlocks non-empty → executePostSamplingHooks (fire-and-forget) → proceed to ⑦

⑦ [Ch14] PreToolUse Hooks fire — can modify input params or block execution

⑧ [Ch06] Permission check
   ├─ deny rule matched → reject immediately ✗
   ├─ ask rule matched → show dialog (sandbox auto-allows exceptions)
   ├─ tool.checkPermissions() → allow (read-only tools return here) / ask / deny
   ├─ bypassPermissions mode → pass through
   ├─ alwaysAllowed rule matched → pass through
   └─ otherwise → show confirmation dialog; denied → return error tool_result, skip execution ✗

⑨ Tool scheduling + execution (feature flag selects path)
   ├─ Default [Ch06] toolOrchestration: consecutive safe → concurrent batch (max 10), unsafe → serial
   ├─ Experimental [Ch07] StreamingToolExecutor (disabled by default)
   │         Starts during LLM stream, dynamic safe/unsafe, no concurrency limit
   │         On error → cascading cancel of sibling tools in same batch
   └─ Each tool goes through runToolUse() → tool.call(), returns tool_result

⑩ AgentTool special path
   ├─ tool.call() → runAgent() → query() → child queryLoop with independent context and tool pool
   └─ [Ch09] Task System: multi-Agent coordination infrastructure
            JSON files + file locks store task state; parent Agent / subAgent share progress via TaskCreate/TaskUpdate

⑪ [Ch14] PostToolUse / PostToolUseFailure Hooks fire
   ├─ PostToolUse (execution succeeded) → can replace MCP output or append extra messages
   └─ PostToolUseFailure (execution failed) → can handle error result

⑫ [Ch06] Result size check
   ├─ Single result > tool-defined limit (max 50k chars) → write to disk, model receives path + 2000-byte preview
   │      └─ Exception: Read tool has no limit, never writes to disk
   └─ Total results this turn > 200k chars → persist largest entries until below threshold

⑬ toolResults[] appended to messages as input history for next LLM call
   ├─ maxTurns exceeded → exit loop
   └─ continue ──→ back to ④

Exit conditions:
   ├─ completed              Normal end (no tool_use)
   ├─ aborted_tools          User interrupted during tool execution
   ├─ aborted_streaming      User interrupted during streaming response
   ├─ max_turns              Exceeded maximum turns
   ├─ blockingLimit          Token limit exceeded (still over after Autocompact)
   ├─ prompt_too_long        Context too long, compression recovery failed
   ├─ image_error            Image size / resize error
   ├─ hook_stopped           PostToolUse Hook blocked (continuation flag)
   ├─ stop_hook_prevented    Stop Hook blocked
   └─ model_error            API error

Reactive Compaction (not a pre-processing step):
   └─ LLM returns prompt_too_long → intercept response → trigger compression → retry current LLM call
```

---

## Ch 01 — Project Overview

| | nanobot | Claude Code |
|---|---|---|
| Language | Python | TypeScript (Bun) |
| Scale | Small | ~500k lines, production-grade |
| Tools | ~10 | 40+ built-in + dynamic MCP |
| Entry point | `loop.py` | `src/query.ts` (1732 lines) |
| UI | None | React+Ink terminal (frontend, skipped) |

**Role**: terminal-native agentic system; the core is an Agent Loop that directly manipulates the local environment.

### Core Agent Files

| File | Responsibility |
|------|----------------|
| `src/query.ts` | Agent Loop core |
| `src/QueryEngine.ts` | Session container wrapping query() |
| `src/Tool.ts` | Tool type definitions |
| `src/tools.ts` | Tool registration & pooling |
| `src/services/tools/toolExecution.ts` | Permission check + hooks + execution |
| `src/services/tools/toolOrchestration.ts` | Concurrent/serial scheduling |
| `src/utils/tasks.ts` | Task system |
| `src/services/compact/` | Conversation compression |
| `src/utils/hooks.ts` | Hooks system |
| `src/utils/thinking.ts` | Thinking mode |

The UI layer only consumes streaming events from query.ts; all core logic lives in query.ts.

### Key File Quick Reference

```
Agent Loop       → src/query.ts + src/QueryEngine.ts
Tool system      → src/Tool.ts + src/tools.ts + src/tools/
Permission system → src/utils/permissions/
Sandbox          → src/utils/sandbox/sandbox-adapter.ts
Hooks            → src/utils/hooks/ + src/types/hooks.ts
Compact          → src/services/compact/
Memory system    → src/memdir/ + src/services/extractMemories/
Context building → src/context.ts
Skill system     → src/skills/
Task system      → src/tools/AgentTool/ + src/utils/task/
Multi-Agent (experimental) → src/coordinator/ + src/utils/swarm/
```

---

## Ch 02 — Tech Stack

**Bun**: ~3x faster startup than Node.js, built-in bundler, single toolchain for run/bundle/test. Trade-offs: weak Windows support, some ecosystem compatibility issues.

**Feature Flag (bun:bundle)**: Flag values are injected at bundle time; branches with `false` are physically removed. The goal is to build different versions (internal / canary / release) from the same codebase without maintaining multiple branches. In the decompiled binary, `feature()` always returns false — all experimental features are off.

**Frontend**: React + Ink, running React components in the terminal. REPL.tsx calls QueryEngine and consumes streaming events to refresh the UI. Agent logic is completely decoupled from the UI.

---

## Ch 03 — Directory Structure

```
src/
├── query.ts / QueryEngine.ts / Tool.ts / tools.ts  ← Agent core
├── tools/        ← 40+ tools, each in its own directory (definition + execution self-contained)
├── services/     ← External interactions (API, MCP, Compact)
├── utils/        ← hooks, tasks, thinking, and other infrastructure
├── skills/       ← Skill system
├── coordinator/  ← Multi-Agent coordination (experimental)
└── screens/ components/ hooks/  ← Frontend, skipped
```

**tools/ structure**: Each tool has its own directory; `tools.ts` handles unified registration. Tool list order is fixed to ensure stable prompt cache hit rates.

Three key functions in `src/tools.ts`:
- `getAllBaseTools()` — returns all built-in tools
- `getTools(context)` — filters by permission / feature flag
- `assembleToolPool(context, mcpTools)` — merges built-in + MCP, deduplicates and sorts

---

## Ch 04 — Startup Flow

**Parallel prefetch**: main.tsx exploits module-load side effects to trigger in parallel before other imports complete: MDM enterprise policy, Keychain (API Key / OAuth), GrowthBook feature flags. Serial would take 135ms+; parallel takes ~40ms.

**Command routing**: After Commander.js parses args, all paths converge into `launchRepl()` — the only difference is the initial message and config passed in.

```
main.tsx
  ├─ Subcommands (/mcp, /doctor, /auth…) → handled individually
  └─ Main command → routed by flag → launchRepl()
       ├─ --resume    Restore a historical session
       ├─ --bridge    IDE bridge mode
       └─ default     Standard interactive REPL
```

**CoordinatorMode**: `src/coordinator/` is a multi-Agent team collaboration mode loaded at startup via feature flag. Disabled by **double lock**: ① `feature('COORDINATOR_MODE') = false` at build time — code never enters the binary; ② even if the code exists, `CLAUDE_CODE_COORDINATOR_MODE=true` env var must be set. Public releases can't reach even the first gate.

**Comparison of two multi-Agent approaches**:

| | AgentTool | CoordinatorMode |
|---|---|---|
| Default state | On | Off (experimental, internal only) |
| Trigger | LLM decides to invoke it | Dedicated Coordinator drives it |
| Role | General multi-Agent | Structured team collaboration, advanced AgentTool |

Day-to-day multi-Agent uses AgentTool; CoordinatorMode is an internal experiment, not available publicly.

---

## Ch 05 — LLM Streaming Call Details

### Agent: QueryEngine | queryLoop | State

**There is no Agent class**, but the concept lives in `queryLoop()`. At runtime there are only three layers:

| Layer | Entity | Scope |
|---|---|---|
| Session | `QueryEngine` (class) | Spans multiple user inputs; holds messages / tool list / permissions |
| Loop | `query()` → `queryLoop()` (function) | Single user input, multiple LLM calls until no tool_use |
| Iteration | `State` (data packet) | Between the end of one LLM call and the start of the next |

`State` (query.ts:204) is the data packet passed between ReAct iterations — not an enum state machine. Fields can be active simultaneously:

```
Working memory (passed every turn)
  ├─ messages          Full conversation history; shrinks after compact; tool results appended each turn
  ├─ toolUseContext    Tool pool, permission callbacks, agent ID
  └─ turnCount         Current turn number; exceeds maxTurns → exit loop

Exception bookmarks (activated only on problems; ignored in normal flow)
  ├─ maxOutputTokensOverride      LLM output truncated → retry this turn at 64k, reset undefined next turn
  ├─ maxOutputTokensRecoveryCount 64k still not enough → inject "please continue" message, up to 3 times then give up
  ├─ hasAttemptedReactiveCompact  Context limit hit → trigger one compression retry, then set true to prevent loop
  ├─ stopHookActive               Stop Hook has blocking error → inject error into messages for LLM to re-reply
  ├─ autoCompactTracking          Active-compact tracking data (compress count, consecutive failure count); reset after compact
  └─ pendingToolUseSummary        Tool summary Promise; awaited and injected into messages at start of next turn

transition (debug use)
  └─ Records "why this turn was entered" (next_turn / reactive_compact_retry etc.) for test assertions
```

**Exception bookmark trigger scenarios:**

- **maxOutputTokensOverride**: stop_reason = max_tokens (LLM output truncated) → temporarily upgrade to 64k for current turn, reset next turn.
- **maxOutputTokensRecoveryCount**: 64k still insufficient → inject hidden message `"Output token limit hit. Resume directly..."` to prompt LLM to continue, max 3 times then give up.
- **hasAttemptedReactiveCompact**: API returns prompt_too_long → compress history and retry once, set true afterward; if limit is hit again, exit loop immediately with `{ reason: 'prompt_too_long' }` (user sees prompt, process doesn't hang). Stop Hook skipped on exit to prevent loops.
- **stopHookActive**: Stop Hook returns blocking error (e.g., dangerous command detected) → inject error into messages for LLM to re-reply; flag preserved during retry to survive compact.
- **autoCompactTracking**: 3 consecutive active-compress failures trigger circuit breaker — a real incident where a session failed 3272 times and wasted 250k API calls per day.

### Agent Loop

```text
Agent Loop (query.ts)

Receives AssistantMessage
  ├─ Push to assistantMessages[]
  ├─ block.type === 'tool_use' → push to toolUseBlocks[]
  └─ Stream ends
       ├─ toolUseBlocks empty → loop ends
       └─ non-empty → enter tool execution


  ├─ Put in assistantMessages[]   // Buffer this turn's assistant output
  ├─ If block.type === 'tool_use'
  │    └─ Push to toolUseBlocks[] // Enters "full tool execution path" in Ch 06
  └─ Forward to outer layers
       ├─ REPL / UI         → append to message list
       └─ SDK / QueryEngine → output to caller + write transcript
  ↓
Turn ends
  ├─ toolResults[] appended to messages
  └─ API call with messages = [...messagesForQuery, ...assistantMessages, ...toolResults]
```

### Agent Message: AssistantMessage

AssistantMessage is the final wrapper for the LLM → Agent information stream (other directions like tool and user belong to UserMessage).

```text
Blocks assembled in claude.ts end up roughly like this:
  1st block complete → yield 1 AssistantMessage (thinking)
  2nd block complete → yield 1 AssistantMessage (text)
  3rd block complete → yield 1 AssistantMessage (tool_use)
Once wrapped as 1 AssistantMessage, it's yielded to query.ts
```

So `AssistantMessage` here is not the "final complete reply for this turn" — it's the **result of a single block being dequeued after assembly**.
If a turn generates `thinking → text → tool_use` in sequence, the outer layer receives 3 `AssistantMessage` objects, each with `message.content` holding only that one block.

The outer fields `type / uuid / timestamp / requestId` are runtime metadata added by Claude Code itself;
the inner `message` mostly follows the native Anthropic message structure, but `content` at this point holds only the current block that just finished assembling.

AssistantMessage example:

```js
{
  type: 'assistant',
  uuid: 'msg-uuid-1',
  timestamp: '2025-...',
  requestId: 'req_xxx',
  message: {
    id: 'api-msg-id',
    role: 'assistant',
    model: 'claude-opus-4-6-...',
    stop_reason: null,
    usage: {...},
    content: [
      {
        type: 'tool_use',   // or text / thinking
        id: 'toolu_xxx',
        name: 'Read',
        input: { ... }      // fully assembled at content_block_stop
      }
    ]
  }
}
```

This `AssistantMessage` is still just the "model-produced message block"; it's not until Ch 06 that the `tool_use block` inside gets treated as an actual "pending tool call" and processed further.

Compared to nanobot: nanobot uses an adapter to convert the native Anthropic format into a unified `LLMResponse`, leveling the structure; Claude Code essentially follows the native message/block structure, only adding local metadata at the outer layer, and yields one message per block granularity.

### AssistantMessage Assembly Flow

**What is a block**: The content of one Anthropic API reply is an array; each element is a block (thinking / text / tool_use); a single reply can contain multiple blocks. During SSE streaming, each block arrives in pieces — claude.ts uses a `contentBlocks[]` array to assemble incrementally, only packaging when complete.

```
After 3-layer SDK processing, arrives here (see "SSE Layered Transport")
  ↓
SSE event arrives at claude.ts, assembly begins (raw shape is roughly {event, content})
  ↓
event [content_block_start] new block starts; creates empty slot at contentBlocks[index] by type
  ├─ text      → { text: '' }
  ├─ tool_use  → { input: '' } (tool params are JSON, deltas assembled into full string)
  └─ thinking  → { thinking: '', signature: '' } (signature is API-issued encrypted signature)
  ↓
event [content_block_delta]  incremental content, token by token appended to slot
  ├─ text_delta        → text += delta.text
  ├─ input_json_delta  → input += delta.partial_json
  └─ thinking_delta    → thinking += delta.thinking
  ↓
event [content_block_stop]  block fully assembled; extract from slot, wrap as AssistantMessage, yield to query.ts
This layer's job is done
─────────────────────────────
After tool execution completes, size check before writing results back to messages:

[Single result]
  ├─ ≤ 50k chars  → put directly into messages
  └─ > 50k chars  → write to disk (session/tool-results/{id}.txt)
                    model receives: 2000-byte preview + file path (wrapped in <persisted-output>)
                    model can use FileReadTool to read the full content

[All tool results total for this turn]
  ├─ ≤ 200k chars → no action
  └─ > 200k chars → persist the largest entries until below threshold
```

### SSE Layered Transport

The Anthropic API server returns each message like this (event+data):

```
event: content_block_start
data: {"type":"content_block_start","index":0,"content_block":{"type":"thinking","thinking":""}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"thinking_delta","thinking":"Let me analyze"}}

event: content_block_stop
data: {"type":"content_block_stop","index":0}
```

The SDK inserts **3 processing layers** between claude.ts and TCP, each with its own buffer, independent of the layers below, ensuring every block arrives complete:

```
TCP byte stream (can be cut at any byte)
  ↓
  Layer 1: iterSSEChunks
    Byte buffer accumulates; yields one complete SSE chunk only when \n\n is found
  ↓
  Layer 2: SSEDecoder
    Reads line by line: "event:" line stores type, "data:" line stores content
    On blank line (\n\n's second \n) → assembled fields form {event, data} and yield
  ↓
  Layer 3: fromSSEResponse
    Whitelist-filter by event type + deserialize JSON.parse(data) → yield {type, index, ...}
  ↓
claude.ts receives complete event objects, enters block assembly (see "Message Assembly")
```

Each layer buffers for completeness independently. claude.ts receives an **event stream**, not a byte stream and not pre-assembled blocks.

**Comparison with nanobot**:

| Dimension | nanobot | Claude Code | Winner |
|---|---|---|---|
| Text output | Waits for entire response before returning | Yields each token immediately | CC ✅ better UX |
| Tool param delivery | Parses after full response | input_json_delta assembled incrementally | CC ✅ available sooner |
| Oversized tool results | Direct truncation, content lost | Persisted to disk, model can read fully | CC ✅ no data loss |
| Thinking support | Returned as a field, no streaming | thinking block streams independently | CC ✅ |
| Complexity | Simple and direct | SSE state machine, multi-block parallel | nanobot ✅ easier to understand |
| Multi-block replies | Single-segment response | One reply can contain thinking+text+multiple tools | CC ✅ richer expression |

---

## Ch 06 — Tool Invocation System

### Tool Interface Design

Defined in `src/Tool.ts`:

| Field | Purpose | In nanobot? |
|---|---|---|
| `name` | Tool name; LLM invokes by name | ✅ |
| `prompt()` | Generates tool description for LLM; injected into API's tools field | ✅ but static string |
| `description()` | Generates human-readable description for permission dialogs | ❌ |
| `inputSchema` (Zod) | Parameter structure validation | ✅ JSON Schema |
| `call()` | Actual execution function | ✅ |
| `isConcurrencySafe()` | Used by scheduler to decide concurrent execution | ❌ |
| `isReadOnly()` | Permission check; read-only tools need no user confirmation | ❌ |
| `isDestructive()` | UI warning only; marks tool red in MCP list, doesn't affect execution | ❌ |
| `interruptBehavior()` | On Ctrl+C: cancel (stop immediately) / block (wait for completion) | ❌ |
| `maxResultSizeChars` | Result size limit; over limit → persist to disk | ❌ |

nanobot's tool interface is flat — the scheduler knows nothing about tool "personality" and can only run serially. Claude Code tools declare their own behavior; the scheduler decides concurrency vs. serial accordingly.

### Full Tool Execution Path (LLM return → result collection)

**[1] SSE stream identifies tool_use (claude.ts)**

```
Already covered above
```

**[2] query.ts collects (query.ts)**

```
Already covered above — block.type === 'tool_use' in AssistantMessage → push to toolUseBlocks[]
```

**[3] Batch scheduling (toolOrchestration.ts)**
```
runTools(toolUseBlocks)
  → partitionToolCalls()  partition by isConcurrencySafe
       ├─ [Grep, Glob] → concurrent (consecutive safe, max concurrency 10)
       ├─ [Bash]       → serial (unsafe)
       └─ [Grep]       → concurrent
  → each batch result yield → query.ts collects into toolResults[]
```

`isConcurrencySafe` is implemented by each tool, three modes:

- Pure read tools → hardcoded `true`; state-mutating tools → hardcoded `false`; not implemented → default `false`
- BashTool is special: parses the actual command dynamically — `git log` is true, `rm` is false
- The scheduler only calls it, never makes its own judgment

**[4] Single-tool execution (toolExecution.ts)**
```
runToolUse(single block)
  ├─ Look up tool by name
  ├─ Zod validate params
  ├─ PreToolUse hooks → can modify input, or block execution
  ├─ canUseTool() permission check
  │    ├─ isReadOnly() → static whitelist (git log/grep/ls etc.), no dialog
  │    └─ non-read-only → show confirmation dialog
  ├─ denied → return error tool_result
  ├─ allowed → tool.call() actual execution
  └─ PostToolUse hooks
       ├─ MCP tool → can replace toolOutput
       └─ Regular tool → append extra messages
```

**[5] Result collection (query.ts)**
```
toolResults[] appended to messages → continue → next LLM call
```

**nanobot comparison**: no permission system, no hooks, no concurrent scheduling — tools are called serially and directly.

---

## Ch 07 — Streaming Execution Engine (disabled by default)

Experimental engine (`config.gates.streamingToolExecution`, **disabled by default**): during LLM streaming, tool_use blocks are queued for execution as soon as they arrive, without waiting for the stream to end.

### StreamingToolExecutor Full Flow

```
Created: new StreamingToolExecutor() at start of queryLoop
  ↓
During LLM streaming:
├─ Receive tool_use block → addTool() enqueue (status = 'queued')
├─ Tools execute concurrently in background (per concurrency rules)
└─ query.ts periodically calls getCompletedResults() to output finished ones (non-blocking)
  ↓
After LLM stream ends:
└─ query.ts calls getRemainingResults() (blocking)
    └─ Internal loop calls getCompletedResults() until all tools complete
```

### Single Tool State Machine

**ToolStatus**:

| State | Meaning | Entry condition | Transitions to |
|------|---------|----------------|----------------|
| `queued` | Enqueued, awaiting scheduling | `addTool()` called | `executing` |
| `executing` | In progress | `canExecuteTool()` is true | `completed` |
| `completed` | Execution finished, result ready | `collectResults()` done (including synthesized errors) | `yielded` |
| `yielded` | Result consumed, terminal state | After `getCompletedResults()` outputs it | none |

No failure state — failed tools receive a synthesized error tool_result and go directly to `completed`.

**Concurrency rules** (`canExecuteTool`): any tool can execute when no tools are executing; when tools are executing, the new tool and all executing tools must all be safe to allow concurrency, otherwise wait. Unsafe tools run exclusively.

### Tool Execution and Output Flow

The main logic ensuring streaming execution lives in the `getCompletedResults` method.

```
Core summary:
├─ unsafe tools run exclusively + block subsequent output (guarantees execution order and safety)
├─ safe tools can run concurrently + output in completion order (may be out of arrival order)
└─ When assembling tool results externally, tool_use_id matches tool_result to tool_use — order-independent

Detailed flow:
getRemainingResults() main loop
├─ while (tools with unfinished work remain)
│   ├─ processQueue() — start queued tools per concurrency rules
│   │   └─ for (tool of tools in arrival order)
│   │       ├─ if (status !== 'queued') → continue
│   │       ├─ Concurrency check:
│   │       │   executingTools = filter tools with status === 'executing'
│   │       │   canExecute = executingTools is empty
│   │       │             || (tool is safe && all executingTools are safe)
│   │       ├─ if (canExecute)
│   │       │   ├─ status = 'executing'
│   │       │   └─ start tool.call()
│   │       └─ else if (!tool.isConcurrencySafe)
│   │           └─ break — unsafe tool waits, blocks further scheduling
│   │
│   ├─ getCompletedResults() — non-blocking (called every loop iteration)
│   │   └─ for (tool of tools in arrival order)
│   │       ├─ Output progress messages first (while pendingProgress non-empty → yield)
│   │       ├─ if (status === 'yielded') → continue
│   │       ├─ if (status === 'completed')
│   │       │   ├─ yield tool.results
│   │       │   └─ status = 'yielded'
│   │       └─ else if (status === 'executing' && !tool.isConcurrencySafe)
│   │           └─ break — unsafe tool executing, blocks subsequent output
│   │
│   └─ if (tools executing && none completed && no progress)
│       └─ await Promise.race(all executing promises) — wait for any to complete
│
└─ Call getCompletedResults() once more at the end — output remaining results
```

### Three-Layer AbortController Architecture

**Important**: StreamingToolExecutor is controlled by `config.gates.streamingToolExecution`, **disabled by default**. When disabled, takes the `runTools()` path with only Layer 1 `toolUseContext.abortController` — no three-layer structure.

**Conceptual layers and AbortController mapping** (parent-child one-way propagation: parent abort → child auto-aborts; child abort → parent unaffected):

```
Agent layer (entire conversation turn)
├─ query.ts: queryLoop()
├─ AbortController: toolUseContext.abortController
└─ Lifecycle: entire query loop
  ↓ creates child

Tool orchestration layer (sibling tool batch: multiple tools may share a batch)
├─ StreamingToolExecutor.ts: constructor
├─ AbortController: siblingAbortController
└─ Lifecycle: single batch of tools (single assistant message)
  ↓ creates child

Single tool layer (single tool execution)
├─ StreamingToolExecutor.ts: processQueue()
├─ AbortController: toolAbortController
└─ Lifecycle: single tool execution
  ↓ passes signal

Tool implementation (BashTool/GrepTool)
└─ Receives signal (read-only), listens to signal.aborted
```

**Why three layers**:

```
User Ctrl+C → stop everything (Layer 1 abort, entire chain auto-aborts)
Bash error → stop siblings, query continues (Layer 2 abort, Layer 1 unaffected)
Permission denied → stop entire query (Layer 3 manually bubbles up to Layer 1)
```

---

## Ch 08 — Thinking / Reasoning Mode

### Thinking Config and Model Support

Defined in `src/utils/thinking.ts`, three types:

| Type | Meaning | Applicable to |
|---|---|---|
| `adaptive` | Model decides its own reasoning budget | New models (default) |
| `enabled + budgetTokens` | Fixed token budget | Older models |
| `disabled` | Thinking disabled | — |

**Model support scope**:

- thinking: all Claude 4+ on 1P/Foundry; 3P (Bedrock/Vertex) only Sonnet 4+ / Opus 4+
- adaptive mode: only opus-4-6 / sonnet-4-6 (unknown new 1P models default to true, forward-compatible)

**API construction**: models supporting adaptive send `{ type: 'adaptive' }`; otherwise send `{ budget_tokens: min(maxOutput-1, budgetTokens) }`.

### Thinking Block Constraints for LLM (3 rules)

**Hard API constraints** (violating returns 400):

1. If context contains thinking blocks in history, current budget must be > 0
2. thinking block cannot be the last block in an AssistantMessage
3. With tool calls, the chain `thinking → tool_use → tool_result → next assistant` must not be broken

**Signature mechanism**: thinking blocks embed an encrypted signature bound to model + API Key; cannot be reused across models or accounts.

**When cleared**: switching to fallback model, `/login` to change account → `stripSignatureBlocks()` removes historical thinking blocks; mid-stream retry → yield tombstone to delete from UI and history.

**Server-side retention**: `context-management-2025-06-27` beta, enabled for Claude 4+ when provider is firstParty/Foundry; not triggered on Bedrock/Vertex; during compaction, server retains thinking blocks.

---

## Ch 09 — Task System

### Persistent Task Board

Unlike `toolUseBlocks[]` (discarded after current-turn execution), Tasks are a **cross-turn, cross-process** persistent coordination mechanism. Core use: LLM decomposes complex requests into multiple Tasks, claimed and executed in parallel by multiple subAgents.

```
Task data structure (src/utils/tasks.ts)
  ├─ id          Auto-increment number (filename is the ID)
  ├─ subject     Task title
  ├─ description Detailed description (sole carrier of context passed across Agents)
  ├─ status      pending → in_progress → completed
  ├─ owner       Agent ID that claimed it
  ├─ blocks      IDs of tasks this task is blocking[]
  ├─ blockedBy   IDs of tasks blocking this task[] (DAG dependency graph)
  └─ metadata    Arbitrary extra data
```

High Water Mark: `max(max file ID, historical record ID)` — prevents ID reuse after reset.

### taskListId Priority

Storage: `~/.claude/tasks/<taskListId>/`, one JSON file per Task, not cleaned up after session ends. taskListId is transparent to LLM; the framework silently resolves it internally on each tool call.

```
Priority (high → low)
  ├─ CLAUDE_CODE_TASK_LIST_ID env var    Externally forced
  ├─ in-process teammate context         Same-process teammate uses leader teamName
  ├─ CLAUDE_CODE_TEAM_NAME env var       Out-of-process teammate (tmux/iTerm2 injection)
  ├─ leaderTeamName (in-memory var)      Set when leader calls TeamCreate
  └─ sessionId                          Fallback, single-Agent isolated
```

### Two-Level Locking for Task Atomicity

Locking is entirely disk-based; no in-memory lock variables. `proper-lockfile` creates a `.lock` file next to the target file; OS guarantees creation atomicity; stale lock detection available after process crash (checks mtime).

| Lock granularity | Target file | Used for |
|--------|-------------|------|
| Task-level lock | `<id>.json` (creates `<id>.json.lock` alongside) | updateTask / regular claim |
| List-level lock | `.lock` (pre-built empty file in tasks dir) | createTask / resetTask / strict claim |

Exponential backoff retry on failure, max 30 tries:

```
Wait time = min(5 × 2^n, 100) ms
1st: 10ms → 2nd: 20ms → … → 5th onward: 100ms (cap reached)
Total ceiling ≈ 2.6s, goal: support 10+ concurrent swarm Agents
```

### Agent Task Claim and Execution Flow

Methods involved:

| Method | Tool | Purpose |
|------|------|------|
| `createTask()` | TaskCreateTool | Create; initially pending, blocks/blockedBy empty |
| `listTasks()` | TaskListTool | List all Tasks (lock-free read) |
| `getTask()` | TaskGetTool | Read a single complete Task |
| `updateTask()` | TaskUpdateTool | Update fields (status/owner/description etc.) \| can call deleteTask internally |
| `blockTask()` | TaskUpdateTool(addBlocks) | Bidirectionally write blocks/blockedBy to establish dependency |
| `claimTask()` | — | Internal tasks.ts function for strict swarm claim, includes atomic checkAgentBusy; TaskUpdateTool in normal use calls updateTask directly, not this path |

Example with Task #2 depending on Task #1:

```
LLM decomposes request → decides to create two serial Tasks
  ↓
TaskCreateTool × 2
  ├─ createTask() → acquire list lock → write ~/.claude/tasks/<id>/1.json { status:pending, blockedBy:[] }
  └─ createTask() → acquire list lock → write 2.json { status:pending, blockedBy:["1"] }
  ↓
TaskUpdateTool → blockTask() → bidirectional write: 1.blocks=["2"], 2.blockedBy=["1"]
  ↓
AgentTool dispatches Agent A and Agent B, both start concurrently
  │
  ├─ Agent A
  │    TaskListTool → listTasks() (lock-free read of all .json)
  │    Finds Task #1 (pending, blockedBy empty)
  │    TaskUpdateTool → updateTask() → acquire task-level lock → write in_progress + owner=A
  │    [Do work: multiple turns of Read/Grep/Edit/Bash toolUseBlocks]
  │    Write results to file (FileWriteTool)
  │    TaskUpdateTool → updateTask() → write completed
  │
  └─ Agent B
       TaskListTool → listTasks()
       Finds Task #2, blockedBy=["1"], Task #1 not completed → blocked, polls and waits
       After Task #1 completes:
       TaskUpdateTool → updateTask() → acquire task-level lock → write in_progress + owner=B
       TaskGetTool → getTask("2") → read description (contains file path written by A)
       Read(file path) → get Task #1 output
       [Do work]
       TaskUpdateTool → updateTask() → write completed
```

**The framework only checks blockedBy, never passes results**: cross-Agent output relies on agreed-upon paths in description + active file reads; the semantic layer is entirely delegated to the LLM.

---

## Ch 10 — Skill System

**A Skill is a Markdown template + executor.** When the user types `/simplify`, the framework expands the template into `ContentBlockParam[]` and injects it into the conversation with `role: user` — equivalent to the user manually pasting a long prompt. The code type is `Command.type === 'prompt'` (`PromptCommand`), key fields:

```
PromptCommand key fields
  ├─ name              Slash command name (/simplify → name: 'simplify')
  ├─ description       Text shown in typeahead
  ├─ source            Origin: bundled / userSettings / projectSettings / mcp / plugin
  ├─ loadedFrom        Load method: bundled / skills / mcp / plugin / managed
  ├─ allowedTools      Extra tools authorized by this skill
  ├─ context           Execution mode: 'inline' (default) / 'fork'
  ├─ agent             subAgent type used in fork mode (default 'general-purpose')
  ├─ model             Specified model; inherits current session if unset
  ├─ userInvocable     false → only model can invoke; /skill by user returns error
  ├─ hooks             Hooks registered when skill activates
  ├─ effort            Effort level passed to subAgent
  └─ getPromptForCommand(args, ctx) → ContentBlockParam[]
```

After `/simplify` triggers, 3 messages are inserted into messages: title line (user-visible), Skill body (`isMeta: true`, LLM-only), permission package (allowedTools / model).

**Three sources** (`loadedFrom`): bundled (compiled into binary, registered on startup), disk (`.claude/skills/` Markdown files), mcp (stub, skipped). Disk skill three-level priority: policy > user (`~/.claude/skills/`) > project (`.claude/skills/`).

**SkillTool** is the model-initiated path: LLM invokes like a tool call `{ name: 'Skill', input: { name: 'simplify' } }`, runs fork subAgent, result returned as tool_result. `user-invocable: false` Skills only travel this path; user typing `/skill` returns an error.

| | nanobot | Claude Code |
|---|---|---|
| Reusable workflows | None | Skill system |
| subAgent trigger | Manual construction | fork automatic / SkillTool |
| Model-initiated trigger | Not supported | SkillTool |

### Custom Skill (disk skill)

Drop a Markdown file into `.claude/skills/` — filename is the command name:

```
---
description: Code review tool          # typeahead text, required
allowed-tools: Bash, Read, Grep        # extra authorized tools
argument-hint: <PR number>             # input placeholder hint
when_to_use: Run before merging PR     # tells model when to auto-trigger
context: fork                          # inline (default) / fork
model: claude-opus-4-6                 # inherits current session if unset
user-invocable: true                   # false → model-only invocation
---

# Body is instructions for the LLM

Your task is to review PR $ARGS...

!`git log --oneline -10`               # inline shell: executed at load time and inlined into prompt
```

Variable substitution: `$ARGS` / `$1 $2 …` (user args), `${CLAUDE_SKILL_DIR}` (skill's directory), `${CLAUDE_SESSION_ID}` (current session). Inline shell disabled for MCP skills.

### Execution Modes

```
User types /simplify
  ↓
processSlashCommand() finds Command (type: 'prompt')
  ↓
  ├─ Branch 1: context: 'inline' (default)
  │    ↓
  │   getPromptForCommand(args) → ContentBlockParam[]
  │    ↓
  │   Insert into messages (title + body + permission package)
  │    ↓
  │   shouldQuery: true → enter normal queryLoop
  │
  └─ Branch 2: context: 'fork' — configured at skill registration or explicit frontend call
       ↓
      prepareForkedCommandContext() prepares subAgent context
       ↓
      runAgent() → independent queryLoop (independent context + token budget)
       ↓
      extractResultText() → takes only the last AssistantMessage text
      (all intermediate tool_use / tool_result / thinking is discarded)
       ↓
      Wrapped in <scheduled-task-result>
       ↓
      isMeta message re-enters main session queue; main LLM can see it next turn
```

---

## Ch 11 — Compact: Conversation Compression

`state.messages` accumulates as conversations grow; before sending to the API, `getMessagesAfterCompactBoundary()` slices from the last compact boundary to control actual token count. When the limit is exceeded, compression replaces old history with a summary + boundary marker, after which the LLM only sees the summary and recent conversation.

### Four-Layer Compression Structure

**Layer 1: Microcompaction — runs silently before every API call, generates no summary**

Public release: time-triggered path still runs; ant-only path and legacy path removed.

```
Time-triggered (gap since last assistant message exceeds threshold, cache is cold)
  └─ Replace old tool results with placeholder [Old tool result content cleared]
     Keep the most recent N entries untouched, directly modify messages content

Count-triggered (ant-only cached path)
  └─ Use cache_edits API to delete old tool results server-side
     Does not modify local messages, only changes server cache, doesn't invalidate prompt cache

Public release: legacy path removed (explicitly noted in source comments),
                directly return { messages }, nothing happens
```

**Layers 2-3: Autocompact — triggered when token count exceeds threshold, generates summary**

Trigger thresholds (assuming 200k model):

Watermarks:
```
  147k warningThreshold     ← show usage warning
  167k autoCompactThreshold ← trigger Autocompact
  177k blockingLimit        ← block new turns, requires manual /compact
```

Derivation (all based on effectiveContextWindow = 200k total - 20k reply reserve = 180k):
```
  180k - 20k (WARNING_THRESHOLD_BUFFER_TOKENS) = 160k (when Autocompact off)
                                                  147k (when Autocompact on, baseline is 167k)
  180k - 13k (AUTOCOMPACT_BUFFER_TOKENS)       = 167k
  180k -  3k (MANUAL_COMPACT_BUFFER_TOKENS)    = 177k
```

> Why subtract 20k: the 200k context_window is a shared read-write total (`input_tokens + max_tokens ≤ 200k`); summarization needs to reserve 20k for output, so the input ceiling shrinks to 180k.

Normal flow: 147k warningThreshold triggers warning → 167k Autocompact kicks in → 3 consecutive failures trigger circuit breaker (`MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES`) → compression skipped thereafter until hitting 177k blockingLimit → exit loop, requires manual `/compact`.

Trigger methods: automatic (token count exceeds threshold) or manual `/compact` (custom summary instructions can be appended).

Compression paths:
```
├─ First try Session Memory Compaction
│    └─ Read Session Memory file directly to assemble summary, no LLM call, fastest
│       ❌ feature flag defaults to false, public release skips
└─ Traditional Compaction (what public release actually uses)
     ├─ ① PreCompact hooks
     ├─ ② Fork subAgent, call LLM to generate summary
     │      └─ Summary request itself hits prompt_too_long
     │           → Drop oldest API round and retry, max 3 times (MAX_PTL_RETRIES)
     │              API round = one LLM call's [assistant reply + tool_results]
     ├─ ③ Snapshot readFileState → clear()
     │      readFileState: LRU Map (path → content/timestamp), written by FileReadTool after reading
     │      After compact, history changed so old cache is stale; snapshot first for later recovery
     ├─ ④ Prepare post-compact attachments in parallel
     │      ├─ Recently read files (≤5): re-read from snapshot paths to prevent LLM "amnesia"
     │      ├─ plan / plan mode attachments: restore /plan state
     │      └─ deferred tools / MCP instructions: re-declare tool lists eaten by compression
     ├─ ⑤ Create boundaryMarker (SystemCompactBoundaryMessage) + summaryMessages (UserMessage)
     │      summaryMessages: isCompactSummary=true, isVisibleInTranscriptOnly=true (hidden in REPL)
     │      Content: "This session is being continued...\nSummary:\n[summary]\n\ntranscript path"
     ├─ ⑥ Re-run SessionStart hooks / PostCompact hooks
     └─ ⑦ Return CompactionResult
```

**Layer 4: Reactive Compaction — triggered after API actually returns 413**

```
LLM returns prompt_too_long (HTTP 413)
  ├─ First try context_collapse drain (❌ feature flag, off in public release)
  └─ tryReactiveCompact()
       ├─ hasAttemptedReactiveCompact = false → execute compression → retry current turn
       └─ hasAttemptedReactiveCompact = true  → return { reason: 'prompt_too_long' }

Only tried once
❌ feature('REACTIVE_COMPACT') = false, entire layer is a stub in public release
```

### Post-Compression Structure

`buildPostCompactMessages()` assembles the new `state.messages` from **CompactionResult**:

```
[boundaryMarker]     type='system', slice anchor for getMessagesAfterCompactBoundary
[summaryMessages]    type='user', LLM summary
[messagesToKeep]     Recently preserved original messages (only in Session Memory path)
[attachments]        File contents / plan / tool declarations
[hookResults]        Results from re-running SessionStart hooks
```

After `normalizeMessagesForAPI` filtering in the next turn, **what LLM actually receives**:

```
{ role: 'user', content: 'This session is being continued...\nSummary:\n[summary]' }
{ role: 'user', content: [...file contents...] }
{ role: 'user', content: [...tools delta...] }
... original user/assistant messages from messagesToKeep ...
{ role: 'user', content: 'new user input' }
```

The boundary marker (type='system') is filtered out; the LLM sees nothing of it and only perceives the conversation as starting from a summary user message.

**Full conversation history** is simultaneously appended to a disk transcript file in real time (`~/.claude/projects/<project>/<sessionId>.jsonl`); compaction does not delete it. The path is noted in summaryMessage; the LLM can actively read it to recover pre-compression details when needed.

```
state.messages    In-memory; replaced with summary after compact
transcript.jsonl  On-disk; append-only, unaffected by compression
```

---

## Ch 12 — Memory System

Whatever form it takes, the memory system's goal is always cross-session context preservation.

Common ground for all three memory types: file-based storage, read via prompt injection. Write triggers differ — Auto Memory and Agent Memory rely on the LLM's autonomous decision; Session Memory relies on an automatic PostSampling hook extraction by the framework. Read filtering is done by Sonnet via semantic matching; the framework handles injection.

### Comparison of Three Memory Types

| | Auto Memory | Session Memory | Agent Memory |
|---|---|---|---|
| Scope | One git repo | One session | user / project / local |
| Storage | `~/.claude/projects/<repo>/memory/` | `~/.claude/session-memory/<sessionId>.md` | user: `~/.claude/agent-memory/<type>/` project: `.claude/agent-memory/<type>/` local: `.claude/agent-memory-local/<type>/` |
| What is stored | Knowledge about user and project (preferences, conventions, external systems) | Key progress of current session (pure notes, no frontmatter) | Expertise accumulated by this Agent type during task execution |
| Write | LLM autonomously uses Write tool | PostSampling hook auto-forks subAgent to extract | subAgent autonomously uses Write tool |
| Read | Sonnet filters and injects each turn (≤5 files) | Read during Compact via Session Memory Compaction path | Injected once into system prompt at Agent spawn |
| Public release | ✅ | ❌ | ✅ |

Auto Memory and Agent Memory use the same file format (frontmatter + body), shared `buildMemoryLines` prompt template; different perspectives — former records "knowledge about user/project", latter records "things this Agent type learned while executing tasks".

### Trigger Flow

**① Session startup (one-time)**

```
CLAUDE.md files loaded → getUserContext()
  Managed → User → Project/Local (root to CWD) → AutoMem(MEMORY.md)
  └─ Inject into userContext, fixed at conversation head with first user message, permanent

Agent Memory Snapshot check (only for user-scope agents, loadAgentsDir.ts)
  ├─ action: 'none'          → skip
  ├─ action: 'initialize'    → overwrite-copy from snapshot to initialize
  └─ action: 'prompt-update' → prompt only, no auto-overwrite
```

**② Each user input (start of each turn)**

```
startRelevantMemoryPrefetch() launched async (non-blocking)
  └─ Sonnet scans filename + description of all files in memory directory
     Selects ≤5 relevant files; excludes already-shown ones; skips single-word inputs
     Result stored in pendingMemoryPrefetch awaiting consumption

MEMORY.md index already in userContext, no extra processing needed
```

**③ During tool execution loop (inside each turn)**

```
Has pendingMemoryPrefetch settled?
  ├─ Yes → filterDuplicateMemoryAttachments (filter files already in readFileState)
  │        → inject as attachment message, visible to LLM next iteration
  └─ No → skip

Auto Memory write (LLM autonomous)
  └─ Write tool → ~/.claude/projects/<repo>/memory/<topic>.md
     Synchronously add one index line to MEMORY.md (both steps required)
```

**④ After each LLM response (PostSampling hook)**

```
extractSessionMemory() (❌ feature flag off in public release)
  shouldExtractMemory() check (both token delta threshold met AND one of the following):
    ├─ Tool call count >= threshold           → trigger
    └─ No tool calls in previous turn (natural breakpoint) → trigger

  Trigger → fork subAgent reads session file → extract key info → write back
```

**⑤ At subAgent spawn**

```
loadAgentMemoryPrompt(agentType, scope) (synchronous, in getSystemPrompt callback)
  └─ Read <agentMemoryDir>/MEMORY.md + all files in directory
     Inject into system prompt; fixed after spawn

Agent Memory write (subAgent autonomous, same as Auto Memory write)
```

### Four File Formats

Auto Memory and Agent Memory use the same format. Two-step save: ① write `.md` file ② add index line to `MEMORY.md`; MEMORY.md truncated after 200 lines, ~150 chars per entry.

```
# MEMORY.md (index, always loaded)
- [User background](user_background.md) — backend dev, new to React
- [Reply style](feedback_response.md) — no trailing summary
- [Merge freeze](project_freeze.md) — frozen until 2026-04-10
- [Bug tracking](reference_bugs.md) — Linear INGEST project

# user_background.md
---
name: User technical background
description: User has backend background, new to React
type: user
---
Deep Go expertise, first time touching React. Frame frontend concepts using backend analogies.

# feedback_response.md
---
name: Reply style
description: No trailing summary at end of replies
type: feedback
---
No summary. Why: user said "I can read the diff". How to apply: no summary paragraph in any reply.

# project_freeze.md
---
name: Merge freeze
description: Freeze non-critical merges until 2026-04-10
type: project
---
Frozen until 2026-04-10. Why: mobile team cutting release branch. How to apply: confirm whether PR is critical before suggesting merge.

# reference_bugs.md
---
name: Bug tracking location
description: Pipeline bugs tracked in Linear INGEST project
type: reference
---
Linear project "INGEST" tracks all pipeline bugs.
```

Before use: files/functions mentioned in memory may no longer exist — grep/check before referencing.

### Snapshot Mechanism

For team collaboration: commit pre-populated Agent memory to git; new members who clone the repo will have it auto-initialized when spawning that type of Agent, no manual configuration needed.

```
# Team commits pre-populated memory in git
.claude/agent-memory-snapshots/<agentType>/snapshot.json  ← version stamp
.claude/agent-memory-snapshots/<agentType>/*.md           ← pre-populated memory files

# At Agent spawn: checkAgentMemorySnapshot()
  ├─ action: 'none'          Local is up-to-date, skip
  ├─ action: 'initialize'    No local memory + snapshot exists → overwrite-copy to local
  └─ action: 'prompt-update' Snapshot is newer than local → prompt only, no auto-overwrite

# Local sync marker (not committed to git)
.snapshot-synced.json  →  { "syncedFrom": "2026-04-01T10:00:00Z" }
```

`replaceFromSnapshot` overwrites rather than merges — deletes all local `.md` files first, then copies. That's why `prompt-update` doesn't auto-execute: to avoid overwriting the team member's own accumulated memory.

---

## Ch 13 — Context Management

On each LLM call, Claude Code assembles context into three regions in the request — the system field, a special first message, and conversation history. Different context types are injected at different positions.

### Full Request Structure

```
── API Request ──────────────────────────────────

  [system]
  ① attribution header       Version fingerprint, prefixed x-anthropic-billing-header
  ② CLI sysprompt prefix     Identity declaration, one of three:
                               Interactive mode        → "You are Claude Code…"
                               Non-interactive + ext SP → "…running within Agent SDK"
                               Non-interactive + no SP  → "You are a Claude agent…"
  ③ ...systemPrompt          Caller-provided body (already contains systemContext)
  ④ ADVISOR_INSTRUCTIONS     Appended as needed (advisor mode)
  ⑤ CHROME_INSTRUCTIONS      Appended as needed (tool search + Chrome tools)

  [messages[0]]  Special messages only, injected by prependUserContext()
  ⑥ userContext, wrapped in <system-reminder>
     ├─ claudeMd    All CLAUDE.md levels concatenated
     └─ currentDate Today's date

  [messages[1..N]]  Conversation history (1 = most recent)
  ⑦ History messages (user/assistant turns)
  ⑧ Tool results (tool_result blocks)
  ⑨ deferred tools list (optional, tool search mode)

─────────────────────────────────────────────────

systemContext and userContext:

systemContext → appendSystemContext() → appended to end of system field
  └─ gitStatus   Current branch, main branch, git user, file status, last 5 commits
                 (snapshot at session start, unchanged for entire session)

userContext → prependUserContext() → messages[0] <system-reminder>
  ├─ claudeMd    All CLAUDE.md levels concatenated
  └─ currentDate "Today's date is 2026-04-05."
```

### CLAUDE.md Loading Mechanism

`getMemoryFiles()` loads in order from low to high priority; files loaded later receive more LLM attention:

```
① Managed   /etc/claude-code/CLAUDE.md + .claude/rules/*.md   Enterprise-wide policy
② User      ~/.claude/CLAUDE.md + ~/.claude/rules/*.md         User global config
③ Project   CLAUDE.md / .claude/CLAUDE.md + .claude/rules/*.md Project conventions, committed to git
④ Local     CLAUDE.local.md                                     Personal project config, not committed

Project / Local discovered from git root toward CWD layer by layer; closer to CWD = higher priority
```

> The User / Project / Local here and Ch 12 Agent Memory's scope use the same scope model: User global, Project team-shared, Local personal private.
>
> **The difference**: CLAUDE.md is pre-written static instructions; the framework has no mechanism to guide the LLM to automatically write to it (vs. Auto Memory which has a complete automatic write path).

**`@include` directive**: use `@path` in a file to reference another file; the referenced file is inserted before the referencing file. Ineffective inside code blocks, circular reference protection, supports relative/absolute/`~/` paths.

`getClaudeMds()` concatenates all files in format `Contents of <path> (<type description>):\n\n<content>`, injected as a whole into `userContext.claudeMd`.

### Tool Permission Context

`ToolPermissionContext` hangs on `AppState`, consolidating permission configurations from all sources into a single snapshot; queried uniformly before each tool call.

```
ToolPermissionContext
  ├─ mode              Global permission mode
  │    ├─ default          Prompt for sensitive operations
  │    ├─ acceptEdits       Auto-accept file edits
  │    ├─ bypassPermissions Skip all checks (--dangerously-skip-permissions)
  │    ├─ dontAsk           Auto-allow, no prompts
  │    ├─ plan              Read-only; enter via /plan, restored from prePlanMode on exit
  │    └─ bubble            subAgent bubbles permission requests up
  │
  ├─ alwaysAllowRules   "Always allow" rule set, stored in buckets by source
  ├─ alwaysDenyRules    "Always deny" rule set, same structure
  ├─ alwaysAskRules     "Always ask" rule set, same structure
  │
  │    Structure: { [source]: string[] }, e.g.:
  │    alwaysAllowRules = {
  │      session:         ["Bash(git *)"],   ← clicked "always allow" in conversation
  │      projectSettings: ["Write(src/*)"],  ← .claude/settings.json
  │    }
  │    source: userSettings / projectSettings / localSettings /
  │            policySettings / flagSettings / cliArg / command / session
  │
  ├─ additionalWorkingDirectories  Extra directories allowed for operations
  └─ shouldAvoidPermissionPrompts  When true, auto-deny prompts (for background Agents)
```

Clicking "always allow" in conversation → appends to `alwaysAllowRules.session`; `/plan` enters read-only mode, original mode stored in `prePlanMode` for restoration on exit.

### subAgent Context Trimming and Isolation

When AgentTool spawns a subAgent, a series of trimming and isolation operations are applied to the context:

```
Parent Agent context
↓
① userContext processing
   ├─ Agent with omitClaudeMd=true (currently only Explore / Plan)
   │    └─ Drop claudeMd, saves ~5-15 Gtok/week (34M+ spawns)
   └─ Other Agents → pass in full

② systemContext processing
   ├─ Explore / Plan type Agents
   │    └─ Drop gitStatus (stale snapshot; run git status when needed)
   └─ Other Agents → pass in full

③ Permission mode isolation
   ├─ Agent defines its own permission mode?
   │    ├─ Parent is bypassPermissions / acceptEdits → parent takes priority, not overridden
   │    └─ Otherwise → override with Agent-defined mode
   └─ Background async Agent → automatically disable permission prompts (no UI)
      Background async but can prompt → wait for auto-check before prompting (avoid unnecessary interruption)

④ allowedTools scope restriction (when provided)
   └─ Clear parent Agent session-level rules, replace with provided tool whitelist
      Preserve cliArg rules (explicitly authorized by SDK; should apply to all subAgents)

⑤ AbortController
   ├─ Synchronous Agent → share parent AbortController (parent cancel → child cancels)
   └─ Async Agent → independent AbortController (runs independently)
```

---

## Ch 14 — Hooks Extension

**What is a Hook**: launch a subprocess at agreed-upon times; the main flow serializes context to JSON and passes it in, then reads subprocess output to decide whether to continue — fundamentally a "executable + stdin/stdout protocol" side-channel callback mechanism. CC extends one type: the **prompt hook** — same trigger timing, but the executor is replaced with a natural-language condition; `$ARGUMENTS` is replaced with the tool call JSON and sent as a UserMessage to Haiku, which returns `{ok: true/false}` to allow or block.

**Sources**: settings.json (user config) / Agent·Skill frontmatter (registered at subAgent startup) / FunctionHook (CC internal TS callback, no shell, session-scoped temporary)

**Executors**: command (subprocess) / prompt (Haiku) / agent (subAgent) / http (external service)

**Events × Return values**:

Events are attached to before/after tool calls (PreToolUse / PostToolUse / PostToolUseFailure), session lifecycle (SessionStart / Stop), subAgent lifecycle (SubagentStart / SubagentStop), permissions (PermissionRequest / PermissionDenied), file changes, MCP interactions, and other nodes.

Return JSON controls main flow: `{decision:"block"}` blocks the tool / `{continue:false}` terminates the Agent / `{async:true}` runs in background without blocking / hookSpecificOutput can modify input params or MCP output. **`approve` cannot bypass settings.json deny rules.**

**MAS intersection**: a subAgent's `Stop` frontmatter hook is automatically converted to `SubagentStop`, enabling validation after the subAgent ends.

---

## Ch 15 — Sandbox & Permission System

### Why Agents Need Sandboxing More Than Regular Programs

Regular programs have a fixed, statically-analyzable attack surface; Agents add a new vector: **prompt injection → LLM behavior changes → tools produce real side effects**. Reading a malicious file can trigger `rm -rf` — something that doesn't exist in regular programs.

Three root causes: LLM output is unpredictable / tools have real side effects / any external content can become "instructions".

The permission system can be socially engineered around; the sandbox is an OS-level hard boundary that cannot be bypassed.

### Two Core Dimensions of Sandboxing and Safety Backstops

There are only two ways an Agent can cause damage: write bad files or make network requests.

**File system**: remounted at process startup; four-directional control `allowWrite` / `denyWrite` / `denyRead` / `allowRead`; deny always takes priority.

**Network**: all outbound traffic denied by default; `allowedDomains` + `WebFetch(domain:x)` permission rules merged into a whitelist.

CC only does rule collection; actual enforcement is handled by `@anthropic-ai/sandbox-runtime`.

**Safety backstops:**

- **Hardcoded denyWrite**: settings.json / `.claude/skills/` / bare git repo feature files are hardcoded as read-only — prevents Agent from modifying permission configs or planting malicious skills
- **Post-command cleanup**: `core.fsmonitor` is a legitimate git hook that auto-executes with CC's permissions when git runs — exploitable via prompt injection. Counter-measure: record feature files not in cwd at startup; immediately delete newly added ones after sandboxed commands finish; window closed before unsandboxed git runs
- **failIfUnavailable**: sandbox failure defaults to silent degradation — a security system that fails should be loud, not silent
- **autoAllowBashIfSandboxed**: when sandbox is enabled, skip Bash permission prompts; OS is already enforcing it, re-prompting is redundant friction

### Permission System vs. Sandbox: Two Defense Layers

**OS implementation of sandbox**: kernel mechanism restricting process syscalls. macOS uses `sandbox-exec`, Linux uses `bwrap + socat`, Windows unsupported. CC delegates to closed-source `@anthropic-ai/sandbox-runtime`; the adapter only does config conversion.

**Fundamental difference between the two layers**: the permission system is CC application-layer soft interception (can be socially engineered — LLM persuades user to click allow in the dialog); the sandbox is OS-layer hard interception, hardened in the kernel at startup, cannot be modified at runtime.

**Permission system execution model**: when a tool call triggers, CC presents a 3-option interaction: `Yes` (allow once) / `Yes, during this session` (allow all in this session) / `No` (deny). After user confirmation, an allow rule is stored in one of five destinations:

```
├─ session         → In-memory only, disappears when session ends
├─ localSettings   → Write to .claude/settings.local.json (gitignored)
├─ projectSettings → Write to project .claude/settings.json
├─ userSettings    → Write to ~/.claude/settings.json (global)
└─ cliArg          → From command-line args, read-only
```

**Two-layer linkage**: permission rules automatically sync into sandbox — `Edit(/src/**)` → `allowWrite`, `WebFetch(domain:x)` → network whitelist. One set of rules, two-layer enforcement.

**Disabled by default** (`sandbox.enabled ?? false`): enable by adding `"sandbox": {"enabled": true}` to settings.json; only supported on macOS / Linux / WSL2.

### Sandbox Implementation Path for Custom MAS

**CC's approach**: Linux/WSL2 uses bubblewrap (bwrap) + socat; macOS uses sandbox-exec; Windows unsupported.

**MAS-specific challenge: sandbox granularity**

Single-Agent sandbox granularity is clear (one sandbox per process). In MAS, an additional decision is needed:

```
├─ Independent sandbox per subAgent
│  Pros: complete isolation, one compromised Agent doesn't affect others
│  Cons: cross-Agent file sharing requires cross-sandbox communication, high complexity
│
└─ Shared sandbox + application-layer permission tiering
   Pros: simple inter-Agent communication
   Cons: one Agent escaping may affect the entire sandbox
```

**CC's choice**: shared sandbox. subAgents run inside the parent Agent's sandbox (`enableWeakerNestedSandbox` config option confirms nested sandbox exists); AgentTool spawns subAgents via in-process calls, no new sandbox instance created. subAgent isolation relies on application-layer permission context, not OS layer.

---

## Ch 16 — MAS toward Harness Engineering

CC uses `bun:bundle`'s `feature()` at build time to check flags; code with `false` is physically removed from the bundle. **The public release simply doesn't contain this code** — it's not runtime if/else. All the following features are off by default and only available in internal builds.

### Three Dimensions of Agent Division of Labor

**Coordination mode (how multi-Agent works)**
```
├─ Single-Agent sequential   → Default REPL
├─ Master-slave delegation   → AgentTool basic usage
├─ Coordinator/Worker        → COORDINATOR_MODE (disabled by default)
└─ Peer parallel             → Swarm tmux (disabled by default)
```

**Execution mechanism (how Agents run)**

```
├─ In-process synchronous   → AgentTool default
├─ In-process asynchronous  → AgentTool async mode
└─ Independent processes    → Swarm tmux
```

**Agent specialization (what is the role)**
```
├─ General-purpose          → general-purpose
├─ Exploration-specialized  → explore (feature-gated)
├─ Planning-specialized     → plan (feature-gated)
├─ Verification-specialized → verification (feature-gated)
├─ Scheduler                → Coordinator (COORDINATOR_MODE)
├─ Executor                 → Worker (COORDINATOR_MODE)
└─ Custom                   → loaded from .claude/agents/ directory
```

### Coordinator / Worker Deep Dive

**What it is**: split "thinking/scheduling" and "hands-on execution" into two roles, preventing a single Agent's context from being overwhelmed by execution details.

**Capability boundaries are physically enforced, not just prompt conventions**:
- Coordinator: no execution tools (no Bash/Edit/Read), only AgentTool / SendMessageTool / TaskStopTool — physically cannot operate directly
- Worker: no global conversation context, receives only a self-contained task, cannot influence overall direction

**Implementation**: same binary; `CLAUDE_CODE_COORDINATOR_MODE=1` switches role, injecting different system prompts + tool sets.

**Execution flow**:
```
User → Coordinator decomposes task, dispatches Workers in parallel
Workers execute asynchronously; results injected as "user messages" via <task-notification> XML
Coordinator reads, synthesizes itself (cannot subcontract understanding), decides to Continue or Spawn new Workers
All tasks complete → Coordinator summarizes and informs user
```

**Continue vs Spawn**: fundamentally "is the Worker's context worth reusing"
```
Explored file = file to modify        →  Continue
Broad exploration but narrow impl     →  Spawn (avoid noise)
Verifying another Worker's code       →  Spawn (need fresh perspective)
Retry on failure                      →  Continue (error context is useful)
```

**Concurrency rules**: read operations parallelize freely / write operations: only one Worker per file group at a time / verification can parallelize with implementation in different file areas.

**MAS takeaways**: scheduler-not-executing is a constraint, not a suggestion; Worker results are async event-driven, not synchronous calls; synthesis is the Coordinator's sole non-delegable responsibility; context is a resource, Continue/Spawn is a reuse decision.

### Swarm: tmux Multi-Process Parallelism

I believe this is the direction of Harness Engineering.

Creates a dedicated tmux session (`claude-swarm`), each Agent maps to a tmux pane; `tmux split-window` splits them; each pane is an independent Claude process. Panes have different colors for easy identification; a mutex prevents concurrent creation races; waits 200ms after shell initialization before starting the Agent. Agents communicate via SendMessageTool.

### KAIROS: Event-Driven Wake-up

Agents are not triggered by active user input but subscribe to events and wake up automatically. Two implementations in CC:

- **PR events**: Coordinator calls `subscribe_pr_activity`; GitHub PR comments / CI results are injected as "user messages" into the conversation
- **Time-gated** (autoDream): automatically triggers background memory consolidation when "gap since last execution exceeds N hours + N sessions accumulated"

---

## Ch 17 — MCP Integration

**MCP (Model Context Protocol)** is an open protocol led by Anthropic, standardizing communication format between LLMs and external tools/data sources. CC is a pure MCP Client and does not host Servers.

### Transport Layer

6 transport types, by use case:
```
├─ stdio      Local process; CC spawns persistent subprocess, pipe communication; 90% of cases
├─ sse        Remote HTTP; Server-Sent Events one-way push
├─ sse-ide    IDE plugin-specific SSE variant
├─ http       StreamableHTTP, new standard, supports bidirectional streaming
├─ ws         WebSocket, bidirectional real-time
└─ sdk        In-process direct reference; testing/embedding
```

stdio essence: CC uses `child_process` to spawn a subprocess (e.g., `npx some-mcp-server`), writes JSON requests to its stdin, reads responses from stdout; closed only when session ends — persistent process, not a run-and-exit command.

### Communication Format

Underlying protocol: **JSON-RPC 2.0** (universal across all transport layers). Tool naming convention: `mcp__{serverName}__{toolName}` (double underscore); server name sanitized by `normalizeNameForMCP()` (non-`[a-zA-Z0-9_-]` chars → `_`). Tool description limit: 2048 chars, truncated if exceeded (OpenAPI-generated servers often have 60KB descriptions).

Call example (CC → github server's list_repos):
```
Request CC → stdin:   { "jsonrpc":"2.0", "id":1, "method":"tools/call",
                        "params": { "name":"list_repos", "arguments":{"org":"anthropics"} } }
Response stdout → CC: { "jsonrpc":"2.0", "id":1,
                        "result": { "content":[{"type":"text","text":"[...]"}], "isError":false } }
```

CC routes internally as `mcp__github__list_repos`, but delivers the original name `list_repos` to the server; the LLM is unaware of the source.

### Tool Registration and Merging

At startup, CC concurrently connects to all configured servers; after each server executes `ListTools`, they are wrapped as `MCPTool` and injected into the tool pool, at the same level as built-in `Bash`/`Write` — **the LLM cannot perceive the source difference**.

Configuration sources (ConfigScope, 6 types):
```
├─ local       Project-local (not committed to git)
├─ project     Project-shared (committed to git, team-wide)
├─ user        User global
├─ enterprise  Enterprise-pushed
├─ claudeai    claude.ai cloud
└─ managed     Dynamically injected by program
```

Connection states: `pending → connected / failed / needs-auth / disabled`; each server independent, no mutual impact.

### Permissions and Authentication

**Channel permissions** (Telegram/iMessage/Discord): when CC triggers a permission dialog, it simultaneously pushes an approval request to the channel server; the human replies `yes xxxxx` / `no xxxxx` on their phone; the server parses this and emits a structured event `notifications/claude/channel/permission`; CC receives it and completes the approval. The approver is a human; CC cannot self-approve. If the channel server is compromised, an attacker could forge approvals — this is a known acceptable risk (a compromised channel can already inject unlimited conversations; self-approval is just faster, capability ceiling unchanged).

**OAuth / XAA**: OAuth for remote server authentication; CC triggers browser authorization flow, token stored in keychain, auto-refreshed on expiry. XAA (Cross-App Access) for claude.ai-hosted servers; cross-app authorization based on Claude account, doesn't use standard OAuth flow.

---

## Ch 18 — Summary: Claude Code Architecture Overview

**1. MAS Scheduling**
CC supports four coordination modes: single Agent / master-slave delegation / Coordinator-Worker / Swarm peer-parallel. Coordinator mode physically separates scheduling from execution — Coordinator has no execution tools, Worker has no global context; division of labor enforced by tool sets, not prompt conventions. Swarm uses tmux for truly independent process parallelism, the heaviest multi-Agent solution currently.

**2. Agent Loop**
The core is `query.ts`'s `while(true)` ReAct loop — calls LLM once per turn, executes tools and loops back if there are tool calls, exits otherwise. All extended capabilities (Hooks, Thinking, Compact, tool scheduling) are layered on top of this loop without replacing it. 10 exit conditions cover normal completion, user interruption, token limits, and all other scenarios.

**3. Context and Compact**
CC treats context as a finite resource and designed a four-layer compression strategy: Microcompaction (runs every turn, removes images and shrinks results) / Session Memory (stores directly to memory, no LLM call) / Traditional (forks subAgent for full summarization) / Reactive (triggered in real-time when LLM returns error). The four strategies are tried in ascending order of cost; only escalates when compression fails.

**4. Persistent Memory**
The memory system has two layers: CLAUDE.md is project-level static knowledge, injected into system prompt on every request; auto memory is cross-session dynamically accumulated user/project preferences, stored under `~/.claude/projects/` indexed by MEMORY.md. Both are plain files; the LLM maintains them via read/write tool calls — no vector database.

**6. Task System**
The Task system is the state-sharing infrastructure for multi-Agent collaboration, using JSON files + file locks for cross-process task state synchronization. Parent Agent creates tasks via TaskCreate; subAgents update progress via TaskUpdate; parent Agent polls to sense completion. File locking ensures safe concurrent writes — a lightweight inter-process communication solution.

**7. Tool System**
Tools are CC's capability units; each tool is self-contained (definition, schema, permission check, execution, UI rendering). The scheduling layer supports two modes: default toolOrchestration (safe tools batched concurrently, unsafe serial, limit 10) and experimental StreamingToolExecutor (starts during stream, no concurrency limit, supports cascading cancellation). MCP tools are dynamically connected via standard protocol and scheduled uniformly with built-in tools.

**8. Skill System**
Skills are reusable prompt workflows stored as Markdown files with frontmatter defining metadata. Users trigger via slash commands; CC reads the file content and expands it into a full prompt injected into the conversation. Skills can define their own Hooks, automatically registered at subAgent startup, enabling workflow-level lifecycle control.

**9. MCP System**
MCP (Model Context Protocol) is CC's tool extension protocol, allowing external services to register tools with CC in a standardized way. CC acts as MCP client, connecting to configured MCP servers at startup, dynamically obtaining tool lists and merging them into the tool pool. MCP tools share the same permission system, Hooks, and scheduling mechanisms as built-in tools.

**10. Permission System and Sandbox**
The permission system is application-layer soft interception — checks settings.json rules before tool calls, prompts user if non-compliant; decisions stored in one of five destinations (session / localSettings / projectSettings / userSettings / cliArg). The sandbox is OS-layer hard interception: macOS uses sandbox-exec, Linux uses bwrap; the two are automatically synchronized via rules — permission rules drive sandbox configuration, one set of rules with two-layer enforcement.
