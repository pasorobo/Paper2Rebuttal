# Add a New LLM Provider

Add support for a new LLM API provider to the Paper2Rebuttal system.

$ARGUMENTS

## Instructions

### Step 1: Add Provider Configuration in `llm.py`

Add a new entry to the `PROVIDER_CONFIGS` dict at the top of `llm.py`:

```python
PROVIDER_CONFIGS: Dict[str, Dict[str, str]] = {
    # ... existing providers ...
    "new_provider": {
        "base_url": "https://api.newprovider.com/v1",
        "env_var": "NEW_PROVIDER_API_KEY",
        "base_url_env_var": "NEW_PROVIDER_API_BASE_URL",
    },
}
```

- If the provider uses the OpenAI-compatible API format, this is typically sufficient.
- If the provider uses a proprietary SDK (like Gemini), you need to add a branch in `LLMClient.__init__()` and a new `_generate_xxx()` method (see the `gemini` branch for reference).

### Step 2: Add Environment Variables in `.env.example`

Add the new API key and optional base URL:

```bash
# New Provider
export NEW_PROVIDER_API_KEY=""
export NEW_PROVIDER_API_BASE_URL="https://api.newprovider.com/v1"
```

### Step 3: Update the Gradio UI in `app.py`

Find the provider dropdown in `app.py` and add the new option. Search for `gr.Dropdown` with `choices=` containing the provider list (e.g., `["openrouter", "qwen", "deepseek", ...]`). Add the new provider name to the list.

Also find the model name mapping/defaults and add a sensible default model for the new provider.

### Step 4: Add Dependencies (if needed)

If the new provider requires a proprietary SDK:
1. Add it to `requirements.txt`
2. Use lazy imports in `LLMClient.__init__()` to avoid import errors when the SDK is not installed

### Provider Types

**OpenAI-compatible** (most providers): Only needs config entry. The existing `_generate_openai_compatible()` method handles these via the `openai` Python SDK.

**Native SDK** (e.g., Gemini): Requires:
1. A check in `LLMClient.__init__()` to initialize the native client
2. A new `_generate_xxx()` method
3. Token usage tracking adapted to the SDK's response format
4. A branch in `LLMClient.generate()` to dispatch to the correct method

### Token Usage Tracking

Ensure the new provider's response includes token usage. The `TokenUsageTracker.add_record()` expects:
- `prompt_tokens` (int)
- `completion_tokens` (int)
- `total_tokens` (int)

Check the provider's API response format and extract these fields in your generate method.
