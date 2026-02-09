# Add a New LLM Provider

Add support for a new LLM API provider.

$ARGUMENTS

## Steps

1. Add config to `PROVIDER_CONFIGS` in `llm.py` (base_url, env_var, base_url_env_var)
2. Add env vars to `.env.example`
3. Add to provider dropdown in `app.py`
4. If non-OpenAI-compatible: add SDK init in `LLMClient.__init__()` and `_generate_xxx()` method

See `skills/add-provider.md` for full details.
