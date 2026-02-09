# Project Overview: Paper2Rebuttal (RebuttalAgent)

Provide a comprehensive overview of the Paper2Rebuttal codebase architecture and design.

## Project Summary

Paper2Rebuttal (RebuttalAgent) is an AI-powered multi-agent system that helps academic researchers craft high-quality rebuttals for peer review comments. It uses a 9-agent pipeline with human-in-the-loop feedback.

**Paper**: arXiv:2601.14171

## Architecture

### Source Files

| File | Purpose |
|------|---------|
| `app.py` | Gradio web UI, session management, user interaction |
| `rebuttal_service.py` | Agent orchestration, session state, core pipeline logic |
| `llm.py` | Multi-provider LLM abstraction (OpenRouter, OpenAI, Qwen, DeepSeek, Gemini, ZhiPu) |
| `arxiv.py` | arXiv paper search, download, and conversion |
| `tools.py` | PDF-to-Markdown (Docling), file utilities, prompt loading |
| `prompts/*.yaml` | System prompts for each agent (YAML format with `name`, `description`, `prompt` fields) |

### Agent Pipeline (9 Agents)

```
Agent1 (Semantic Encoder)     -> Compress paper to high-density format
Agent2 (Issue Extractor)      -> Extract reviewer concerns as structured issues
Agent2-Checker                -> Validate/correct extracted issues
  ┌─ Per question loop ──────────────────────────────────────┐
  │ Agent3 (Literature Retrieval) -> Decide if search needed  │
  │ Agent4 (Reference Filter)     -> Select relevant papers   │
  │ Agent5 (Reference Analyzer)   -> Analyze supporting lit.  │
  │ Agent6 (Strategy Generator)   -> Create rebuttal strategy │
  │ Agent7 (Strategy Reviewer)    -> Optimize strategy        │
  │ Agent7-HITL (Human Feedback)  -> Revise per user input    │
  └───────────────────────────────────────────────────────────┘
Agent8 (Rebuttal Writer)      -> Write formal rebuttal letter
Agent9 (Rebuttal Reviewer)    -> Polish final rebuttal
```

### Key Design Patterns

- **Agent classes** (`Agent1`-`Agent9`): Each in `rebuttal_service.py`, follows pattern:
  - `__init__()` accepts context, temperature, log_dir
  - `_build_context()` loads YAML prompt via `load_prompt("N.txt")` using legacy name mapping
  - `run()` calls `get_llm_client().generate()` and logs input/output to `logs/`
  - Some have `extract()` for structured output parsing (JSON)

- **Prompt loading**: `tools.py:load_prompt()` maps legacy names (e.g., `"1.txt"` -> `"semantic_encoder.yaml"`) and extracts the `prompt` field from YAML

- **LLM abstraction**: `llm.py:LLMClient` supports OpenAI-compatible APIs and native Gemini SDK, with retry logic and token tracking

- **Session persistence**: `SessionState` dataclass with JSON serialization to `gradio_uploads/{session_id}/logs/session_summary.json`

- **PDF conversion**: Uses Docling library with global lock for thread safety, supports CPU/CUDA

### Directory Layout at Runtime

```
gradio_uploads/{session_id}/
├── paper.pdf / paper.md
├── review.txt
├── logs/
│   ├── agent{N}_input.txt / agent{N}_output.txt
│   ├── agent7_hitl_q{N}_r{M}_input.txt / output.txt
│   ├── interaction_q{N}.json
│   ├── session_summary.json
│   ├── token_usage.json
│   └── final_rebuttal.txt
└── arxiv_papers/
    ├── {id}_{title}.pdf
    └── {id}_{title}.md
```

### Dependencies

- `docling==2.30.0` (PDF parsing, heavy dependency)
- `gradio==6.2.0` (Web UI)
- `openai==2.14.0` (LLM client)
- `google-generativeai>=0.8.0` (Gemini SDK)
- `PyYAML>=6.0` (Prompt loading)
- `python-dotenv>=1.0.0` (Environment config)

### Running

```bash
python app.py --port 8080              # CPU mode
python app.py --device cuda --port 8080 # GPU mode (recommended)
```
