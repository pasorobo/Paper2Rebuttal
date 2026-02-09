# Debug Paper2Rebuttal Issues

Diagnose and fix issues in the Paper2Rebuttal system.

$ARGUMENTS

## Key Debugging Resources

- **Logs**: `gradio_uploads/{session_id}/logs/` contains all agent I/O
- **Session state**: `session_summary.json` in logs dir
- **Token usage**: `token_usage.json` in logs dir

## Common Issues

1. **LLM errors**: Check API key in `.env`, retry logic in `llm.py` (3 attempts, exponential backoff)
2. **PDF conversion**: Docling global lock in `tools.py`, check `--device cuda` flag
3. **Question parsing**: Agent2 output needs `[q1]...[/q1]` format, check `agent2_output.txt`
4. **JSON parsing**: Agent3/4 output, check `_fix_json_escapes()` for LaTeX issues
5. **arXiv download**: Rate limiting (403), fallback to abstract-only markdown
6. **Session recovery**: `restore_session_from_disk()` rebuilds from log files

See `skills/debug.md` for full debugging guide.
