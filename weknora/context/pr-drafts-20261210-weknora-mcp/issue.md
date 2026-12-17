## Bug: @MCP pinning still treats an unset mcp_selection_mode as "all", while tool registration treats it as "none"

### Affected Component

Backend Service & API

### Bug Description

Since #5450, `registerMCPTools` treats an empty `mcp_selection_mode` as `"none"`: an agent that never configured MCP services registers no MCP tools. #5883 aligned the agent editor with that, and the chat `@` menu (`normalizeSelectionMode` in `Input-field.vue`) already behaved the same way.

One path still uses the opposite reading. `resolvePerRequestMCPScope` in `internal/application/service/session_agent_qa.go` has:

```go
case "all", "":
    effective = mentioned
```

and `applyPerRequestMCPScope` only rejects mentions when the mode is an explicit `"none"`. So a chat request that carries `mcp_service_ids` against an agent with an unset mode pins those services (`PinnedMCPServiceIDs`) even though no MCP tools were registered for the run. The pinned IDs then drive the must-use hint built by `resolvePinnedMCPServiceInfos` (`agent_service.go`), naming tools the agent cannot call, and they propagate to collaboration child agents via `agent_collaboration_inherited.go`.

The comment above the shared-agent guard in the same file (`session_agent_qa.go`, ~L556) still documents the old semantics — "An unset MCP mode means 'all' at runtime" — which no longer matches `registerMCPTools`.

### Steps to Reproduce

1. Create an agent and never touch its MCP selection (leave `mcp_selection_mode` empty — e.g. an agent created before the field existed, or a built-in whose config omits it).
2. Send a chat request against that agent with a non-empty `mcp_service_ids` field (the shipped `@` menu will not offer MCP services for such an agent, so this needs an API client or an older frontend).
3. Observe the server log: `Applied per-request @MCP priority: requested=[...] mode= pinned=[...]` — the mention was pinned.
4. The run registers no MCP tools (`MCP services disabled by agent config` path in `registerMCPTools`), yet the prompt's must-use hint references the pinned services.

### Expected Behavior

An unset `mcp_selection_mode` is rejected the same way `"none"` is: nothing to pin, no must-use hint for unregistered tools — matching `registerMCPTools` (#5450), the editor (#5883) and the `@` menu.

### Actual Behavior

The mention is pinned and the must-use hint names tools that were never registered for the run.

### WeKnora Version

main @ 22f68558b4f8d68fad06de61532d12bad5cee77e

### Deployment Method

Source

### Operating System

Linux

### Relevant Logs

```shell
Applied per-request @MCP priority: requested=[mcp-a] mode= pinned=[mcp-a]   # unset mode, tools never registered
```

### Confirmation

- [x] I have searched existing issues and confirmed this is a new one
