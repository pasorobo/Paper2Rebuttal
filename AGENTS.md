# Paper2Rebuttal (RebuttalAgent) - AI Agent Instructions

## Project Overview

Paper2Rebuttal is an AI-powered multi-agent system for generating academic paper rebuttals. It processes reviewer comments through a 9-agent pipeline with human-in-the-loop feedback.

**Paper**: arXiv:2601.14171

## Architecture

### Source Files

- `app.py` - Gradio web UI and session management (entry point: `python app.py --port 8080`)
- `rebuttal_service.py` - Core agent pipeline orchestration, Agent1-Agent9 classes, RebuttalService, SessionState
- `llm.py` - Multi-provider LLM client (OpenRouter, OpenAI, Qwen, DeepSeek, Gemini, ZhiPu)
- `arxiv.py` - arXiv paper search, download, source/PDF conversion
- `tools.py` - PDF-to-Markdown (Docling), prompt loading from YAML, utility functions
- `prompts/*.yaml` - System prompts for each agent (YAML with `name`, `description`, `prompt` fields)

### Agent Pipeline

1. **Agent1** (Semantic Encoder): Compresses paper text - `prompts/semantic_encoder.yaml`
2. **Agent2** (Issue Extractor): Extracts reviewer issues as `[q1]...[/q1]` tagged blocks - `prompts/issue_extractor.yaml`
3. **Agent2-Checker**: Validates extracted issues - `prompts/issue_extractor_checker.yaml`
4. **Agent3** (Literature Retrieval): Decides search need, outputs JSON - `prompts/literature_retrieval.yaml`
5. **Agent4** (Reference Filter): Selects relevant papers, outputs JSON - `prompts/reference_filter.yaml`
6. **Agent5** (Reference Analyzer): Analyzes supporting literature - `prompts/reference_analyzer.yaml`
7. **Agent6** (Strategy Generator): Creates rebuttal strategy with to-do list - `prompts/strategy_generator.yaml`
8. **Agent7** (Strategy Reviewer): Optimizes strategy - `prompts/strategy_reviewer.yaml`
9. **Agent7-HITL**: Incorporates human feedback - `prompts/strategy_human_refinement.yaml`
10. **Agent8** (Rebuttal Writer): Writes formal rebuttal letter - `prompts/rebuttal_writer.yaml`
11. **Agent9** (Rebuttal Reviewer): Polishes final rebuttal - `prompts/rebuttal_reviewer.yaml`

### Key Patterns

- Agent classes follow: `__init__()`, `_build_context()`, `run()`, optional `extract()`
- Prompts loaded via `tools.py:load_prompt()` with legacy name mapping (`"1.txt"` -> `"semantic_encoder.yaml"`)
- All LLM calls go through `llm.py:LLMClient.generate(instructions, input_text)`
- Session state persisted to `gradio_uploads/{session_id}/logs/session_summary.json`
- Agent I/O logged to `gradio_uploads/{session_id}/logs/agent{N}_*.txt`

### Critical Format Dependencies

- Agent2 output: `[q1]...[/q1]` tags - parsed by `_parse_questions()` regex
- Agent3 output: JSON `{need_search, queries, links, reason}` - parsed by `Agent3.extract()`
- Agent4 output: JSON `{selected_papers}` - parsed by `Agent4.extract()`

### Development

```bash
conda create -n rebuttal python=3.10 && conda activate rebuttal
pip install -r requirements.txt
cp .env.example .env  # Configure API key
python app.py --device cuda --port 8080
```

### Skill Files

Detailed task-specific guides are available in `skills/`:
- `skills/overview.md` - Architecture overview
- `skills/add-agent.md` - Adding a new agent
- `skills/modify-prompt.md` - Modifying agent prompts
- `skills/add-provider.md` - Adding LLM providers
- `skills/debug.md` - Debugging guide
- `skills/setup.md` - Environment setup
- `skills/test-agent.md` - Testing agents in isolation
- `skills/refactor-agent.md` - Refactoring agents
