# Wave 2: Implementation D - Event Dispatch and Veto

## Summary

Wired `before_tool_call` and `after_tool_call` hooks into both tool execution paths with full veto support and context threading.

## Changes Made

### 1. `src/plugins/types.ts`

Added `blocked` and `blockReason` fields to `PluginHookAfterToolCallEvent`:

```typescript
export type PluginHookAfterToolCallEvent = {
  toolName: string;
  params: Record<string, unknown>;
  result?: unknown;
  error?: string;
  durationMs?: number;
  /** True if the tool call was blocked by before_tool_call hook veto */
  blocked?: boolean;
  /** Reason provided when tool call was blocked */
  blockReason?: string;
};
```

### 2. `src/agents/pi-tool-definition-adapter.ts`

**Signature change**: Added optional `hookContext` parameter:

```typescript
export function toToolDefinitions(
  tools: AnyAgentTool[],
  hookContext?: { agentId?: string; sessionKey?: string },
): ToolDefinition[];
```

**Context threading**: Created `toolCtx` object with full context for all `runAfterToolCall` calls:

```typescript
const toolCtx = {
  toolName: normalizedName,
  agentId: hookContext?.agentId,
  sessionKey: hookContext?.sessionKey,
};
```

**Veto handling**: When `before_tool_call` blocks, fires `after_tool_call` with `blocked: true` before throwing:

```typescript
if (hookOutcome.blocked) {
  const hookRunner = getGlobalHookRunner();
  if (hookRunner?.hasHooks("after_tool_call")) {
    await hookRunner.runAfterToolCall(
      {
        toolName: normalizedName,
        params: isPlainObject(params) ? params : {},
        blocked: true,
        blockReason: hookOutcome.reason,
      },
      toolCtx,
    );
  }
  throw new Error(hookOutcome.reason);
}
```

**Double-firing prevention**: Added `!beforeHookWrapped` guards around all `after_tool_call` emissions in the adapter. Tools wrapped with `wrapToolWithBeforeToolCallHook` now fire their own `after_tool_call`, so the adapter skips firing for those tools.

### 3. `src/agents/pi-tools.before-tool-call.ts`

**Added `after_tool_call` emission** in `wrapToolWithBeforeToolCallHook`:

1. **On veto (blocked)**: Fires `after_tool_call` with `blocked: true, blockReason` before throwing error
2. **On success**: Fires `after_tool_call` with `result` after `recordLoopOutcome`
3. **On error**: Fires `after_tool_call` with `error` after `recordLoopOutcome`, before re-throwing

Context is properly threaded using:

```typescript
const toolCtx = {
  toolName: normalizedToolName,
  agentId: ctx?.agentId,
  sessionKey: ctx?.sessionKey,
};
```

## Execution Paths Coverage

| Path                       | before_tool_call       | after_tool_call         | Context |
| -------------------------- | ---------------------- | ----------------------- | ------- |
| Adapter (non-wrapped tool) | Yes                    | Yes                     | Full    |
| Adapter (wrapped tool)     | Skipped (already done) | Skipped (wrapper fires) | Full    |
| Wrapper                    | Yes                    | Yes (new)               | Full    |

## Veto Contract

When `before_tool_call` returns `{ block: true, blockReason: "..." }`:

1. Tool execution is prevented
2. `after_tool_call` fires with `{ blocked: true, blockReason: "..." }`
3. Error is thrown with `blockReason` message

This allows plugins to:

- Track all tool call attempts (including blocked ones)
- Distinguish between blocked calls and actual failures
- Log/audit veto decisions

## Issues Encountered

1. **No TypeScript compiler available**: Dependencies not installed in this environment, so type-checking was done via code review only.

2. **Double-firing coordination**: Had to add `!beforeHookWrapped` guards in adapter to ensure only one path fires `after_tool_call`. The logic is:
   - If tool is NOT wrapped with before-hook -> adapter fires after-hook
   - If tool IS wrapped -> wrapper fires after-hook, adapter skips

3. **Unused variable warning potential**: `afterParams` computed in success path but only used when `!beforeHookWrapped`. This is intentional - the wrapped tool's params are consumed from the Map and used by the wrapper itself.

## Files Modified

| File                                       | Lines Changed                                  |
| ------------------------------------------ | ---------------------------------------------- |
| `src/plugins/types.ts`                     | +4 (blocked, blockReason fields)               |
| `src/agents/pi-tool-definition-adapter.ts` | +35 (context param, veto handling, guards)     |
| `src/agents/pi-tools.before-tool-call.ts`  | +50 (after_tool_call emission in all outcomes) |
