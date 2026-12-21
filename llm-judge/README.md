## LLM-as-a-judge for translation evaluation

LLM-judge pipeline for finnish <-> english translation quality evaluation with MQM scoring

### Installation

```
cd llm-judge
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

```

### Configuration

Copy `.env.example` to `.env` and edit as needed:

| Variable | Default | Description |
| ---- | ----- | ------ |
| JUDGE_BASE_URL | http://localhost:11434 | Ollama server |
| JUDGE_API_KEY | None | API-key |
| JUDGE_MODEL | None | Model to use as the judge |
| TRANSLATE_IN | None | path to translation files (FI-EN) |
| TRANSLATE_OUT | None | path to translation files (EN-FI) |
| RESULTS_DIR | results | directory to save results |


### Usage

for args check `cli.py` 

Simple run: `python cli.py`

