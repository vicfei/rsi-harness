# PR-B：fix/early-missing-gguf-config-error → Fixes #25（叠在 PR-A 上）

## Title

Fail fast when a local GGUF file has no config bundle

## Body

Fixes #25

Depends on the #11 branch (`fix/preserve-gguf-model-reference`): the check lives in the same `create_model_config` branch and its tests build on that branch's cases. Happy to rebase once it lands.

### Summary

Most GGUF distributions do not bundle the original model's Hugging Face files. When a local GGUF file's directory has no `config.json` and neither `--hf-config-path` nor `--tokenizer` is given, serving used to fail deep inside config loading — or later with an unrelated error — with nothing pointing at the actual cause (the OOM confusion described in #25).

The offline-decidable case is now rejected up front in `EngineArgs.create_model_config` with both remedies spelled out: place the original model's config/tokenizer files next to the GGUF file, or pass `--hf-config-path` pointing at the original model.

This addresses the review feedback on #78: explicit `--hf-config-path` (or `--tokenizer`) setups are never rejected, because pointing at the original repo is the supported remedy when the GGUF directory carries no config. Remote `repo:quant` references are not checked — they resolve through the normal download path.

### Testing

- New cases: missing `config.json` raises `ValueError` before any config resolution runs; a `config.json` next to the file, an explicit `--hf-config-path`, and an explicit `--tokenizer` all proceed.
- `pytest tests/test_plugin.py -k "engine_args or reference or hf_config_path or explicit_tokenizer or config_bundle or speculator"` — all pass.
- End-to-end on CPU against vLLM nightly, no monkeypatching: with a real local GGUF file and no companion config, `EngineArgs.create_model_config()` raises the `ValueError` above before `ModelConfig` construction; with `--hf-config-path` pointing at real `Qwen/Qwen3-0.6B` config files, the full chain (config resolution + tokenizer load) succeeds.
- `pre-commit run --files vllm_gguf_plugin/plugin.py tests/test_plugin.py` — clean.

