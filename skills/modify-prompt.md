# Modify an Agent Prompt

Modify or tune an existing agent's system prompt in the Paper2Rebuttal pipeline.

$ARGUMENTS

## Instructions

### Prompt File Locations

All prompts are YAML files in the `prompts/` directory:

| Agent | Prompt File | Legacy Name |
|-------|-------------|-------------|
| Agent1 (Semantic Encoder) | `prompts/semantic_encoder.yaml` | `1.txt` |
| Agent2 (Issue Extractor) | `prompts/issue_extractor.yaml` | `2.txt` |
| Agent2-Checker | `prompts/issue_extractor_checker.yaml` | `2_c.txt` |
| Agent3 (Literature Retrieval) | `prompts/literature_retrieval.yaml` | `3.txt` |
| Agent4 (Reference Filter) | `prompts/reference_filter.yaml` | `4.txt` |
| Agent5 (Reference Analyzer) | `prompts/reference_analyzer.yaml` | `5.txt` |
| Agent6 (Strategy Generator) | `prompts/strategy_generator.yaml` | `6.txt` |
| Agent7 (Strategy Reviewer) | `prompts/strategy_reviewer.yaml` | `7.txt` |
| Agent7-HITL (Human Feedback) | `prompts/strategy_human_refinement.yaml` | `7_h.txt` |
| Agent8 (Rebuttal Writer) | `prompts/rebuttal_writer.yaml` | `8.txt` |
| Agent9 (Rebuttal Reviewer) | `prompts/rebuttal_reviewer.yaml` | `9.txt` |

### YAML Format

Each prompt file follows this structure:

```yaml
name: agent_name_snake_case
description: One-line description of the agent's purpose
prompt: |
  Multi-line system prompt text here.

  Use YAML literal block scalar (|) to preserve newlines.
  Markdown formatting is supported within the prompt.
```

### How Prompts Are Loaded

1. Agent classes in `rebuttal_service.py` call `load_prompt("LEGACY_NAME")` (e.g., `load_prompt("1.txt")`)
2. `tools.py:load_prompt()` maps the legacy name to the YAML filename via `PROMPT_NAME_MAPPING`
3. The `prompt` field is extracted from the YAML and returned as a string
4. The agent class then concatenates this prompt with input context in `_build_context()`

### How Prompts Are Used in Context

Each agent builds context differently. The general pattern in `_build_context()`:

```python
instructions = load_prompt("N.txt")  # System prompt from YAML
return f"{instructions}\n[input_label]\n{input_data}\n"
```

This combined string is passed as `input_text` to `LLMClient.generate()`, while a brief instruction like "Please think carefully..." is passed as the `instructions` (system message).

### Modification Guidelines

1. **Read the current prompt** before modifying - understand what the agent expects as input and output
2. **Check the agent's `_build_context()`** in `rebuttal_service.py` to understand how the prompt is composed with input data
3. **Check downstream agents** - output format of one agent may be expected by the next agent
4. **Test with actual data** - run the app and check `gradio_uploads/{session_id}/logs/` for agent input/output files
5. **Preserve output format markers** - if the prompt defines output format (e.g., `[q1]...[/q1]` tags, JSON schema), downstream parsing in `extract()` methods depends on it

### Critical Format Dependencies

- **Agent2 output format**: Uses `[q1]...[/q1]` tags parsed by `_parse_questions()` in `RebuttalService`
- **Agent3 output format**: JSON with `need_search`, `queries`, `links`, `reason` fields parsed by `Agent3.extract()`
- **Agent4 output format**: JSON with `selected_papers` array parsed by `Agent4.extract()`
- If you change these output formats, you MUST update the corresponding parsing code
