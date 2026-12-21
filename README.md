# Utilizing AI in industrial manufacturing – Proof-of-Concept Projects

Proof-of-concept implementations for my master's thesis


> These are research prototypes, not production software.

## Projects

| Project | Use case | Thesis section |
|---|---|---|
| `agentic-rag/` | Operator Q&A over MES production data and fault logs | x.x |
| `multilingual-assistant/` | Manual search and guided troubleshooting in Finnish | x.x |
| `llm-judge/` | Evaluating FI↔EN translation quality of small models | x.x |

### agentic-rag
An agentic RAG pipeline for analysing manufacturing production data (MES).
The LLM calls deterministic analytics functions as tools and retrieves supporting
documents such as fault logs.

### multilingual-assistant
A RAG pipeline over machine user manuals and troubleshooting guides.
Users ask in Finnish; queries are translated to English for retrieval and answers
are translated back. Troubleshooting uses a human-in-the-loop step where the user
picks the situation that matches their alarm.

### llm-judge
An LLM-as-a-judge pipeline that scores the translation step of `multilingual-assistant`
using Multidimensional Quality Metrics (MQM), alongside chrF.


## Requirements
- Python 3.11+, Node.js 24+ (for the web UI)
- Ollama 0.34+
- API key for the judge model (llm-judge only)
- Tested on CPU only (Intel i7, 32 GB RAM)

### Models
The projects work with any model served through Ollama. Set the model in each
project's config (see its README). The results in the thesis were produced with:

- Answer generation (RAG): `Qwen2.5 14B`
- Translation (compared in llm-judge): `Llama3.2 3B`, `Qwen2.5 7B`, `Qwen2.5 14B`, `TranslateGemma 4B`
- Judge: Claude Sonnet 5.5 (via API)

Pull the default models before the first run e.g. 'ollama pull qwen2.5:14b-instruct'.

Each project has its own `requirements.txt` and setup guide. See its README.

## Data
- MES data is synthetic and included in 'agentic-RAG/data`
- Siemens SINUMERIK manuals are not included because of copyright. See `multilingual-assistant/README.md` for where to get them and where to put them.

