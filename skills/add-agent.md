# Add a New Agent to the Pipeline

Add a new agent to the Paper2Rebuttal multi-agent pipeline. The user will describe what the new agent should do.

$ARGUMENTS

## Instructions

Follow these steps to add a new agent:

### Step 1: Create the Prompt YAML

Create a new YAML file in `prompts/` following the existing format:

```yaml
name: <agent_name_snake_case>
description: <one-line description>
prompt: |
  <system prompt text>
```

Reference existing prompts for style:
- `prompts/semantic_encoder.yaml` (Agent1)
- `prompts/strategy_generator.yaml` (Agent6)
- `prompts/rebuttal_writer.yaml` (Agent8)

### Step 2: Register the Prompt Name Mapping

In `tools.py`, add an entry to `PROMPT_NAME_MAPPING` dict (~line 338):

```python
PROMPT_NAME_MAPPING = {
    # ... existing mappings ...
    "NEW_ID.txt": "your_new_agent.yaml",
}
```

### Step 3: Implement the Agent Class

In `rebuttal_service.py`, create a new Agent class following the established pattern:

```python
class AgentN:
    """Description of what this agent does"""
    def __init__(self, <inputs>, temperature: float = 0.5, log_dir: str = None):
        self.<inputs> = <inputs>
        self.temperature = temperature
        self.log_dir = log_dir
        self.final_text = None

    def _build_context(self) -> str:
        instructions = load_prompt("NEW_ID.txt")  # Uses the mapping
        return f"{instructions}\n[input_label]\n{self.<input>}\n"

    def run(self) -> str:
        model_input = self._build_context()
        instructions_text = "Please think carefully and rigorously."

        if self.log_dir:
            with open(os.path.join(self.log_dir, "agentN_input.txt"), "w", encoding="utf-8") as f:
                f.write(f"=== INSTRUCTIONS ===\n{instructions_text}\n\n=== MODEL INPUT ===\n{model_input}")

        self.final_text, _ = get_llm_client().generate(
            instructions=instructions_text,
            input_text=model_input,
            enable_reasoning=True,
            temperature=self.temperature,
            agent_name="AgentN_description",
        )

        if self.log_dir:
            with open(os.path.join(self.log_dir, "agentN_output.txt"), "w", encoding="utf-8") as f:
                f.write(self.final_text or "(empty)")

        return self.final_text
```

Key conventions:
- All agents use `get_llm_client().generate()` from `rebuttal_service.py`
- `generate()` takes `instructions` (system message) and `input_text` (user message)
- Log both input and output to `self.log_dir` for debugging and session recovery
- Use `agent_name` parameter for token tracking
- If the agent returns structured data (JSON), add an `extract()` method (see `Agent3`, `Agent4`)

### Step 4: Integrate into the Pipeline

In `rebuttal_service.py`, find the `RebuttalService` class and integrate the new agent into the appropriate method:

- `run_initial_analysis()`: For agents that run once at the beginning (like Agent1, Agent2)
- `process_single_question()`: For agents that run per-question (like Agent3-Agent7)
- `generate_final_rebuttal()`: For agents that run at the end (like Agent8, Agent9)

### Step 5: Update the UI (if needed)

If the new agent produces user-visible output or requires user interaction, update `app.py`:
- Add display components in the Gradio UI
- Update progress messages via `session.log_collector.add()`
- Update `session_summary.json` serialization in `_save_session_summary()`

### Step 6: Update Session Recovery

If the new agent produces persistent output, update `_load_session_from_dir()` and `_hydrate_question_from_logs()` in `RebuttalService` to handle session recovery for the new agent's outputs.
