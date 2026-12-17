## Title

fix(agent): reject @MCP pinning for an unset selection mode

## Body

Fixes #<issue>

### Summary

#5450 made `registerMCPTools` treat an empty `mcp_selection_mode` as `"none"` (no MCP tools registered), and #5883 aligned the agent editor with that. The per-request @MCP pinning path was missed: `resolvePerRequestMCPScope` still handled `""` under `case "all", ""`, and `applyPerRequestMCPScope` only rejected an explicit `"none"`. A request carrying `mcp_service_ids` against an unset-mode agent therefore pinned services whose tools were never registered, feeding the must-use hint (`resolvePinnedMCPServiceInfos`) names the agent cannot call and propagating the pins to collaboration children.

This PR aligns the pinning path with the settled semantics:

- `resolvePerRequestMCPScope` coerces an unset mode to `"none"` up front, the same normalization #5450 applied in `registerMCPTools`.
- `applyPerRequestMCPScope` rejects unset-mode mentions with its own log line instead of falling through to the misleading "outside agent preset" warning.
- The comment above the shared-agent guard in `buildAgentRunConfig` no longer claims an unset mode "means 'all' at runtime"; the guard itself is kept as defense in depth.

### Verification

- New cases in `session_agent_qa_scope_test.go` cover unset mode (own and shared) at both the resolver and the apply level; they fail on unpatched `main` (`TestResolvePerRequestMCPScope_UnsetModeRejectsMention`, `TestResolvePerRequestMCPScope_SharedUnsetModeRejectsMention`, `TestApplyPerRequestMCPScope_UnsetModeDoesNotPin`) and pass with the change.
- Existing pinning behavior is covered by the prior tests in the same file: `selected` intersection, `all` free pinning, explicit `none` rejection, shared-agent preset clamping — all unchanged.
- `go test ./internal/application/service/ -run 'MCPScope'` green; `gofmt` clean.

### Notes

The shipped frontend cannot produce this state (the `@` menu hides MCP for unset-mode agents); the trigger is an API client or an older frontend sending `mcp_service_ids`. No behavior changes for agents with an explicit mode.
