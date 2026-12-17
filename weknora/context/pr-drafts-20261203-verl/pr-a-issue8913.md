# PR-A：fix/update-weights-naive-expandable-segments → Fixes verl#8913

## Title

[worker] fix: restore expandable segments when the naive weight sync fails

## Body

Fixes #8913

### Summary

The naive branch of `ActorRolloutRefWorker.update_weights` disables expandable segments up front and re-enables them only at the end of the happy path. Any failure in between — the rollout rejecting the sync, a resume error, the distributed barrier — leaves expandable segments disabled for the rest of the worker's lifetime, silently degrading every later CUDA allocation. The non-naive branch already restores them in a `try/finally`; this mirrors that guard around the naive sync body.

The change is control-flow only (`try/finally` + re-indent): the happy path executes the same statements in the same order.

### Testing

- `tests/workers/test_update_weights_expandable_segments_on_cpu.py`: three cases driven through the real decorated method on a bare worker with a mocked engine/rollout — naive failure, naive success, and a regression guard for the non-naive branch's pre-existing try/finally. The two naive tests fail on unpatched `main` (the restore never runs).
- `git diff -w upstream/main` on the touched file shows only `+ try:` / `+ finally:` (plus ruff-format splitting one now over-wide call): the happy path is re-indentation only, so behavior on success is provably unchanged.
- `pytest tests/workers -k on_cpu --continue-on-collection-errors`: 546 passed; the collection errors are GPU-only backends missing from the local env (megatron / vllm / sglang), identical with and without the patch.
- `pre-commit run` (ruff, ruff-format, mypy, and the repo's local hooks): clean.

Not covered locally: a real multi-GPU colocated sync — no behavior change is expected on the happy path, so the CPU guard plus CI review should carry it.
