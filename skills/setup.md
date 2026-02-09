# Setup Paper2Rebuttal Development Environment

Set up and configure the Paper2Rebuttal project for development or deployment.

$ARGUMENTS

## Setup Instructions

### Prerequisites

- Python 3.10+
- conda (recommended) or virtualenv
- (Optional) CUDA-capable GPU for fast PDF parsing
- (Optional) pandoc for LaTeX source conversion

### Installation

```bash
# Create environment
conda create -n rebuttal python=3.10
conda activate rebuttal

# Install dependencies
pip install -r requirements.txt

# (Optional) GPU support - install PyTorch with CUDA first
# See: https://pytorch.org/get-started/locally/
```

### Configuration

```bash
# Copy environment template
cp .env.example .env
```

Edit `.env` and configure ONE provider's API key:

| Provider | Env Variable | Default Model |
|----------|-------------|---------------|
| OpenRouter | `OPENROUTER_API_KEY` | `google/gemini-3-flash-preview` |
| OpenAI | `OPENAI_API_KEY` | (user-specified) |
| Qwen | `QWEN_API_KEY` | (user-specified) |
| DeepSeek | `DEEPSEEK_API_KEY` | (user-specified) |
| Gemini | `GEMINI_API_KEY` | (user-specified) |
| ZhiPu | `ZHIPUAI_API_KEY` | (user-specified) |

Each provider also supports a `*_API_BASE_URL` override for custom endpoints.

### Running

```bash
# CPU mode (slow PDF parsing)
python app.py --port 8080

# GPU mode (recommended, ~4x faster PDF parsing)
python app.py --device cuda --port 8080
```

The Gradio web UI will be available at `http://localhost:8080`.

### Project Structure

```
Paper2Rebuttal/
├── app.py                 # Gradio web UI (entry point)
├── rebuttal_service.py    # Agent pipeline & orchestration
├── llm.py                 # LLM provider abstraction
├── arxiv.py               # arXiv search & download
├── tools.py               # PDF conversion & utilities
├── prompts/               # Agent system prompts (11 YAML files)
├── requirements.txt       # Python dependencies
├── .env.example           # API key template
└── gradio_uploads/        # Runtime session data (gitignored)
```

### Development Notes

- **No test suite exists** - test manually via the Gradio UI or by running agents in isolation
- **Session data** is stored in `gradio_uploads/` (not committed to git)
- **First run** downloads Docling AI models from Hugging Face (may be slow)
- **Thread safety**: PDF conversion uses a global lock; session state uses per-session locks
- **Encoding**: Input files auto-detected across UTF-8, GBK, GB2312, Latin-1
