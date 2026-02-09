# Modify an Agent Prompt

Modify or tune an existing agent's system prompt.

$ARGUMENTS

## Prompt Files

| Agent | File |
|-------|------|
| Agent1 (Semantic Encoder) | `prompts/semantic_encoder.yaml` |
| Agent2 (Issue Extractor) | `prompts/issue_extractor.yaml` |
| Agent2-Checker | `prompts/issue_extractor_checker.yaml` |
| Agent3 (Literature Retrieval) | `prompts/literature_retrieval.yaml` |
| Agent4 (Reference Filter) | `prompts/reference_filter.yaml` |
| Agent5 (Reference Analyzer) | `prompts/reference_analyzer.yaml` |
| Agent6 (Strategy Generator) | `prompts/strategy_generator.yaml` |
| Agent7 (Strategy Reviewer) | `prompts/strategy_reviewer.yaml` |
| Agent7-HITL | `prompts/strategy_human_refinement.yaml` |
| Agent8 (Rebuttal Writer) | `prompts/rebuttal_writer.yaml` |
| Agent9 (Rebuttal Reviewer) | `prompts/rebuttal_reviewer.yaml` |

## Critical: Output Format Dependencies

- **Agent2**: `[q1]...[/q1]` tags parsed by `_parse_questions()` regex
- **Agent3**: JSON `{need_search, queries, links, reason}` parsed by `Agent3.extract()`
- **Agent4**: JSON `{selected_papers}` parsed by `Agent4.extract()`

Changing these formats requires updating the corresponding parsing code.

See `skills/modify-prompt.md` for full details.
