# Refactor an Existing Agent

Refactor or improve an existing agent in the Paper2Rebuttal pipeline.

$ARGUMENTS

## Instructions

### Agent Architecture Reference

All agents follow a consistent pattern in `rebuttal_service.py`:

```
class AgentN:
    __init__(inputs, temperature, log_dir)  # Configuration
    _build_context() -> str                  # Compose prompt + input
    run() -> str                             # Execute LLM call, log, return
    extract() -> structured_data             # (Optional) Parse structured output
```

### Key Files to Modify

1. **Agent class**: `rebuttal_service.py` - the agent implementation
2. **Prompt**: `prompts/<agent_name>.yaml` - the system prompt
3. **Orchestration**: `RebuttalService` methods in `rebuttal_service.py`:
   - `run_initial_analysis()` - Agent1, Agent2, Agent2-Checker
   - `process_single_question()` - Agent3, Agent4, Agent5, Agent6, Agent7
   - `revise_with_feedback()` - Agent7-HITL
   - `generate_final_rebuttal()` - Agent8, Agent9
4. **UI**: `app.py` - if user-facing behavior changes

### Agent Dependencies (Data Flow)

```
Agent1 output -> Agent2 input (paper_summary)
Agent2 output -> parsed into questions list
  Per question:
    Agent3 output -> Agent4 input (search results)
    Agent4 output -> Agent5 input (selected papers)
    Agent5 output -> Agent6 input (reference_paper_summary)
    Agent6 output -> Agent7 input (initial strategy)
    Agent7 output -> displayed to user -> Agent7-HITL input (with feedback)
  All strategies -> Agent8 input
  Agent8 output -> Agent9 input
```

### Refactoring Checklist

- [ ] Read the current agent class and its prompt YAML
- [ ] Read the `_build_context()` method to understand input composition
- [ ] Check upstream agents to understand what input data looks like
- [ ] Check downstream agents/parsing to understand expected output format
- [ ] If changing output format, update corresponding `extract()` method and all callers
- [ ] Update prompt YAML if the system instructions need changes
- [ ] Verify session recovery still works (`_hydrate_question_from_logs()`, `_load_session_from_dir()`)
- [ ] Test the agent in isolation (see `test-agent` skill)
- [ ] Test the full pipeline flow through the Gradio UI

### Common Refactoring Tasks

**Splitting an agent into two**: Create two new agent classes, add both prompt YAMLs, update the orchestration method to call them sequentially, and pass intermediate results.

**Changing output format**: Update the prompt YAML, the `extract()` method, and any regex/JSON parsing in downstream code. Search for the agent's output variable name across `rebuttal_service.py`.

**Adding parallel execution**: Use `ThreadPoolExecutor` (already used for reference paper processing). Ensure thread safety with the session state lock.

**Changing temperature/model**: Each agent's temperature is set in `__init__`. Models are global via `LLMClient`. To use per-agent models, pass the `model` parameter to `get_llm_client().generate()`.
