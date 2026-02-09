# Debug Paper2Rebuttal Issues

Diagnose and fix issues in the Paper2Rebuttal system.

$ARGUMENTS

## Debugging Guide

### Log Files

All agent inputs and outputs are saved to `gradio_uploads/{session_id}/logs/`:

| File Pattern | Content |
|-------------|---------|
| `agent{N}_input.txt` | Full input sent to agent N |
| `agent{N}_output.txt` | Raw output from agent N |
| `agent{N}_q{Q}_input.txt` | Per-question agent input (Agent3-7) |
| `agent{N}_q{Q}_output.txt` | Per-question agent output |
| `agent7_hitl_q{Q}_r{R}_input.txt` | HITL revision R input for question Q |
| `agent7_hitl_q{Q}_r{R}_output.txt` | HITL revision R output |
| `interaction_q{Q}.json` | User feedback history for question Q |
| `session_summary.json` | Full session state snapshot |
| `token_usage.json` | Token consumption per agent |
| `final_rebuttal.txt` | Generated rebuttal letter |

### Common Issues

#### 1. LLM API Errors
- Check `llm.py` retry logic: 3 attempts with exponential backoff (2s, 4s, 8s)
- Rate limit detection: looks for keywords like "rate limit", "too many requests" in response text
- Verify API key and provider in `.env`
- Check base URL overrides via `*_API_BASE_URL` env vars

#### 2. PDF Conversion Failures
- Docling uses a global `PDF_CONVERT_LOCK` in `tools.py` - only one conversion at a time
- First run downloads AI models from Hugging Face (~slow)
- GPU mode: set `--device cuda` flag when launching `app.py`
- Check `DOCLING_DEVICE` environment variable
- Fallback: If conversion fails, system creates metadata-only markdown with abstract

#### 3. Question Parsing Errors
- Agent2 output must use `[q1]...[/q1]` tag format
- Parsed by `_parse_questions()` in `RebuttalService` using regex: `r'\[q(\d+)\](.*?)\[/q\1\]'`
- Check `agent2_output.txt` and `agent2_checker_output.txt` for malformed tags

#### 4. JSON Parsing Errors (Agent3, Agent4)
- Agent3 returns JSON with `need_search`, `queries`, `links`, `reason`
- Agent4 returns JSON with `selected_papers` array
- `_fix_json_escapes()` in `tools.py` handles LaTeX backslash issues
- Check raw output for malformed JSON, especially with LaTeX formulas containing backslashes

#### 5. arXiv Download Issues
- Rate limiting: 403 errors with retry logic (3 attempts, 2s delay)
- Fallback: Creates abstract-only markdown when PDF download fails
- Check proxy settings: `ARXIV_DIRECT_OPENER` bypasses proxy for arxiv.org domains
- Source archive conversion requires `pandoc` for best results

#### 6. Session Recovery
- Session state saved to `session_summary.json` after each major step
- `restore_session_from_disk()` attempts to rebuild state from logs
- Paper summary restored from `agent1_output.txt` if not in summary JSON
- Question states hydrated from individual agent output files

### Debugging Workflow

1. **Find the session directory**: `gradio_uploads/{session_id}/`
2. **Check `session_summary.json`** for overall state and question statuses
3. **Read agent input/output files** to find where the pipeline failed
4. **Check token_usage.json** for API call patterns
5. **Reproduce**: Use the saved input files to re-run a specific agent in isolation

### Running a Single Agent in Isolation

```python
from rebuttal_service import init_llm_client, Agent1
init_llm_client(api_key="your-key", provider="openrouter")
agent = Agent1(paper_file_path="path/to/paper.md", log_dir="/tmp/debug")
result = agent.run()
print(result)
```
