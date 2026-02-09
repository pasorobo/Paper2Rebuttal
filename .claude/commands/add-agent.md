# Add a New Agent to the Pipeline

Add a new agent to the Paper2Rebuttal multi-agent pipeline. The user will describe what the new agent should do.

$ARGUMENTS

## Steps

1. **Create prompt YAML** in `prompts/` with `name`, `description`, `prompt` fields
2. **Register mapping** in `tools.py` `PROMPT_NAME_MAPPING` dict
3. **Implement Agent class** in `rebuttal_service.py` following the pattern: `__init__`, `_build_context()`, `run()`, optional `extract()`
4. **Integrate into pipeline** in `RebuttalService` methods: `run_initial_analysis()`, `process_single_question()`, or `generate_final_rebuttal()`
5. **Update UI** in `app.py` if agent produces user-visible output
6. **Update session recovery** in `_load_session_from_dir()` / `_hydrate_question_from_logs()`

See `skills/add-agent.md` for detailed instructions and code templates.
