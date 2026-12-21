## Agentic RAG for manufacturing production data

An agentic RAG assistant for shop-floor operators. 
It answers questions about production operations using MES data, 
and it finds supporting information such as fault logs in unstructured documents


### Data

#### MES data (synthetic)

The production data is **bold synthetic** and it was generated to look like a typical high-mix low-volume job shop. About 4000 rows covering

* jobs and operations
* setup, run and downtime
* scrap
* OEE components

The data s served from a mock MES API (data/data_api.py) rather than read directly from a file, to mimic how the assistant
would connect to a real MES

Schema (main fields)

| Field | type | description |
| ----- | ----- | ----- |
|

#### Documents

Fault logs (data/raw/fault_reference.md) describes a fault code and what is the recommended way to fix it

### Design: the LLM does not calculate

All numerical analysis is done by deterministic Python functions exposed to the agent as tools. The LLM only:

* chooses which tool to call
* fills in the parametres (time range, job, work center,...)
* explains the result in natural language

### Tools

| Tool | What it does | Parameters |
| -------- | ------- | ------- |
| routings | how products have been routed historically base on product family | product family |
| most_common | what has caused the most downtime, what faults occur the most | time range,  |
| search_documents | Retrieves relevant chunks from fault logs | query |

### Installation

**bold Requirements:** Python 3.11+, ollama 0.34+
'''bash

'cd agentic-RAG'
'python -m venv .venv'
'source .venv/bin/activate'
'pip install requirements.txt'

'# pull model from ollama'
'ollama pull [model]'


### Configureation

Copy .env.examoke to .env and edit as needed:

| Variable | Default | Description |
| ------- | ------- | ------- |
| OLLAMA_BASE_URL | http://localhost:11434 | Ollama server |
| LLM_MODEL | Qwen2.5:14b-instruct | Model used by the agent |
| EMBEDDING_MODEL | multilingual-e5-large | Model used for document embeddings |
| DATA_ENPOINT | http://localhost:5173 | Mock MES API endpoint |
| VECTOR_STORE_DIR | data/chroma_store | Location of the document index |

### Usage

'# 1. MES API'
'cd data'
'uvicorn data_api.app'

'# 2. run agent'
'python main.py'

### Example questions

| Question | Route | Tool(s) used) |
| ------ | ------ | -------- |
| what workstation has caused the most downtime last week  | Analytics | most_common |
| New product is in family [product_family], how could it be routed | Analytics | routings |
| What fault has happened the most last week and what does it mean | both | most_common, search_documents |

### Adding a new tool

1. Write a detereministic function in analytics/mes_analytics.py that takes explicit parameters and returns structured output
2. Wrap the new tool to @tool decorator in app/tools.py by giving it a clear docstring. The agent uses it to decide when to call the tool (check the other tools for reference)


