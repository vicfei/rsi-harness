# PR-A：fix/preserve-gguf-model-reference → Fixes #11

## Title

Preserve the GGUF reference in engine args for startup logs

## Body

Fixes #11

### Summary

`EngineArgs.create_model_config` overwrote `model` with the HF config source, so the engine startup log printed the original model (`model='Qwen/Qwen3-0.6B'`) while a quantized GGUF file was actually being served — only `served_model_name` revealed the real weights.

This PR keeps the GGUF reference in `model` and hands the config source to `hf_config_path` instead. `ModelConfig` already resolves the HF config and the generation config from `hf_config_path` in preference to `model` (`get_config(self.hf_config_path or self.model, ...)`), so resolution behavior is unchanged apart from the naming. Because the tokenizer defaults to `model`, it is now pointed at the config source explicitly.

Same direction as #77 (closed by its author before review); the resolution logic in `_get_gguf_config_source` is untouched.

### Testing

- `pytest tests/test_plugin.py -k "engine_args or reference or hf_config_path or explicit_tokenizer or config_bundle or speculator"` — updated the existing engine-args test (which asserted the old overwrite of `model`) and added cases for a local GGUF file, a remote `repo:quant` reference, and an explicit `--hf-config-path`.
- `pytest tests/test_gguf_utils.py` — 28 passed.
- `pre-commit run --files vllm_gguf_plugin/plugin.py tests/test_plugin.py` — clean.
- End-to-end on CPU against vLLM nightly (`0.35.0rc1.dev130`), no monkeypatching: built a real `EngineArgs.create_model_config()` chain with a local GGUF file and the actual `Qwen/Qwen3-0.6B` config + tokenizer files, for both an explicit `--hf-config-path` and a companion `config.json` directory. The resulting `ModelConfig` keeps `model` at the GGUF path, loads `model_type=qwen3`, `architectures=['Qwen3ForCausalLM']`, `max_model_len=40960`, and `get_tokenizer(mc.tokenizer)` instantiates and encodes correctly. Running the same fixture on unpatched `main` reproduces the reported symptom (`model` shows the config source) with otherwise identical resolution, confirming the change only affects naming.
- What was not tested locally: a GPU serve run (startup log line under a real engine) — the log line prints `ModelConfig.model`, which is covered by the chain above.


With `vllm serve ./model.Q4_K_M.gguf --hf-config-path Qwen/Qwen3-0.6B`, the startup line now names the served weights in `model=` instead of the config source.
