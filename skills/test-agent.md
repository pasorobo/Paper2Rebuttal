# Test an Individual Agent

Test a specific agent in the Paper2Rebuttal pipeline in isolation.

$ARGUMENTS

## Instructions

### Running an Agent in Isolation

Each agent class in `rebuttal_service.py` can be instantiated and run independently. First initialize the LLM client, then create and run the agent.

### Agent Test Templates

#### Agent1 (Semantic Encoder) - Paper compression
```python
from rebuttal_service import init_llm_client, Agent1
init_llm_client(api_key="YOUR_KEY", provider="openrouter", model="google/gemini-3-flash-preview")
agent = Agent1(paper_file_path="path/to/paper.md", temperature=0.4, log_dir="/tmp/test_agent1")
result = agent.run()
print(f"Output length: {len(result)} chars")
```

#### Agent2 (Issue Extractor) - Extract review questions
```python
from rebuttal_service import init_llm_client, Agent2
init_llm_client(api_key="YOUR_KEY", provider="openrouter")
agent = Agent2(paper_summary="<compressed paper text>", review_file_path="path/to/review.txt", log_dir="/tmp/test_agent2")
result = agent.run()
# Check for [q1]...[/q1] tag format
```

#### Agent3 (Literature Retrieval) - Search decision
```python
from rebuttal_service import init_llm_client, Agent3
init_llm_client(api_key="YOUR_KEY", provider="openrouter")
agent = Agent3(paper_summary="<text>", review_question="<question>", num=1, log_dir="/tmp/test_agent3")
result = agent.run()
need_search, queries, links, reason = agent.extract()
print(f"Need search: {need_search}, Queries: {queries}")
```

#### Agent6 (Strategy Generator) - Rebuttal strategy
```python
from rebuttal_service import init_llm_client, Agent6
init_llm_client(api_key="YOUR_KEY", provider="openrouter")
agent = Agent6(
    paper_summary="<text>",
    review_question="<question>",
    reference_paper_summary="<reference summaries>",
    num=1,
    log_dir="/tmp/test_agent6"
)
result = agent.run()
```

### Verifying Output

1. Check the `log_dir` for `agentN_input.txt` and `agentN_output.txt`
2. For agents with structured output (Agent3, Agent4), verify the `extract()` method parses correctly
3. Compare output format against what downstream agents expect
4. Check `token_usage.json` in the log directory for API consumption

### Using Existing Session Data

To test with real data from a previous session:

```python
import os

session_dir = "gradio_uploads/<session_id>"
logs_dir = os.path.join(session_dir, "logs")

# Read previous agent output as input for next agent
with open(os.path.join(logs_dir, "agent1_output.txt")) as f:
    paper_summary = f.read()
    # Extract just the FINAL TEXT section if it has markers
    if "=== FINAL TEXT ===" in paper_summary:
        paper_summary = paper_summary.split("=== FINAL TEXT ===")[1].split("=== THINKING ===")[0].strip()
```
