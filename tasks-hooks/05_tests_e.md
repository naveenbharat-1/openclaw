# Test Results: Tool Call Hooks (Wave 2 - Agent E)

## Test File

`src/plugins/hooks.tool-call.test.ts`

## Test Run Summary

```
 Test Files  1 passed (1)
      Tests  9 passed (9)
   Start at  18:57:16
   Duration  10.79s
```

## Test Cases Implemented

### before_tool_call hook

| #   | Test Case                                               | Status |
| --- | ------------------------------------------------------- | ------ |
| 1   | receives correct event payload with toolName and params | PASS   |
| 2   | blocks tool execution when hook returns block=true      | PASS   |
| 3   | blocked tool call includes blockReason in error         | PASS   |
| 4   | sessionKey is present in hook context                   | PASS   |
| 5   | allows hook to modify parameters                        | PASS   |
| 6   | executes tool normally when no hooks registered         | PASS   |
| 7   | continues execution when hook throws                    | PASS   |

### after_tool_call hook (via handlers)

| #   | Test Case                                 | Status |
| --- | ----------------------------------------- | ------ |
| 8   | receives result and durationMs on success | PASS   |
| 9   | receives error on tool failure            | PASS   |

## Coverage

All 8 design test cases from the test plan are implemented:

1. **before_tool_call fires with correct payload** - Verified toolName is normalized to lowercase, params object is passed correctly
2. **deny return blocks execution** - Verified execute() is not called when block=true
3. **deny produces structured result** - Verified error message contains blockReason
4. **after_tool_call fires with result/error/durationMs** - Split into 2 tests (success + failure paths)
5. **sessionKey present in context** - Verified context contains sessionKey, agentId, toolName
6. **Hook allows parameter modification** - Verified merged params passed to execute()
7. **No hooks bypass** - Verified runBeforeToolCall not called when hasHooks returns false
8. **Hook error resilience** - Verified execution continues when hook throws

## Mocking Strategy

- Used `vi.hoisted()` for hoisted mock setup before imports
- Mocked `hook-runner-global.js` to return controllable mock runner
- Mocked `diagnostic-session-state.js` to avoid test pollution
- Mocked `tool-loop-detection.js` to isolate hook behavior from loop detection
- Used `createToolHandlerCtx` helper for after_tool_call tests via handlers

## Key Assertions

```typescript
// Payload structure
expect(hookRunner.runBeforeToolCall).toHaveBeenCalledWith(
  { toolName: "readfile", params: { path: "/tmp/file.txt" } },
  { toolName: "readfile", agentId: "main", sessionKey: "session-123" },
);

// Veto mechanism
await expect(tool.execute(...)).rejects.toThrow("denied by policy");
expect(execute).not.toHaveBeenCalled();

// Parameter modification
expect(execute).toHaveBeenCalledWith("call-1", { cmd: "ls", mode: "safe" }, ...);

// Error resilience
hookRunner.runBeforeToolCall.mockRejectedValue(new Error("hook crashed"));
await tool.execute(...);
expect(execute).toHaveBeenCalled(); // execution continues
```

## Issues Encountered

None. All tests passed on first run after dependencies were installed.

## Files Created

- `src/plugins/hooks.tool-call.test.ts` (259 lines)
