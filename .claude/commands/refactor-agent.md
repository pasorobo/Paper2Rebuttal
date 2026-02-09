# Refactor an Existing Agent

Refactor or improve an existing agent in the pipeline.

$ARGUMENTS

## Data Flow

```
Agent1 -> Agent2 -> questions -> [Agent3->4->5->6->7->7-HITL] per Q -> Agent8 -> Agent9
```

## Checklist

- Read current agent class and prompt YAML
- Check upstream/downstream data dependencies
- Update `extract()` if output format changes
- Update session recovery code
- Test in isolation and full pipeline

See `skills/refactor-agent.md` for full details.
