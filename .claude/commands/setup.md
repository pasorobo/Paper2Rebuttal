# Setup Development Environment

Set up and configure the Paper2Rebuttal project.

$ARGUMENTS

## Quick Setup

```bash
conda create -n rebuttal python=3.10 && conda activate rebuttal
pip install -r requirements.txt
cp .env.example .env
# Edit .env with your API key
python app.py --device cuda --port 8080
```

See `skills/setup.md` for full details.
