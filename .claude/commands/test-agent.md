# Test an Individual Agent

Test a specific agent in the pipeline in isolation.

$ARGUMENTS

## Quick Template

```python
from rebuttal_service import init_llm_client, AgentN
init_llm_client(api_key="YOUR_KEY", provider="openrouter")
agent = AgentN(<inputs>, log_dir="/tmp/test")
result = agent.run()
```

See `skills/test-agent.md` for per-agent templates and verification steps.
