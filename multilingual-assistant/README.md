## Multilingual assistant for searching machine manuals and troubleshoot issues



### Installation

```
cd multilingual-assistant
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.py

#pull models through ollama
ollama pull [model]

cd ui
npm install
```

### Configuration

Copy `.env.example` to `.env` and edit as needed:

| Variable | Default | Description |
| ------ | ------- | ------ |
| OLLAMA_BASE_URL | http://localhost:11343/v1 | Ollama server |
| OLLAMA_MODEL | qwen2.5:14b-instruct | Model used to generate answer |
| TRANSLATE_MODEL | translategemma:4b | Model used to translate queries and answers |
| EMBEDDING_MODEL | multilingual-e5-large | Model used for document embeddings |
| VECTOR_STORE_DIR | data/chroma_store | Location of document index |
| MANUALS_COLLECTION | manuals | Chroma collection |
| TROUBLESHOOT_COLLECTION | troubleshoot | Chroma collection |
| FRONTEND_ORIGIN | http://localhost:5173 | Web GUI origin |

### Before usage add data

create data folders
`mkdir data/raw/manuals data/raw/troubleshoot`

Download data for manuals and/or troubleshoot guides, e.g. Siemens data:

data/raw/manuals/ : https://cache.industry.siemens.com/dl/files/547/109748547/att_923550/v1/808D_808D_ADV_turning_op_man_0617_en-US.pdf

data/raw/troubleshoot/ : https://cache.industry.siemens.com/dl/files/569/109748569/att_923584/v1/808D_808D_ADV_service_man_0617_en-US.pdf

#### Extracting cases from troubleshoot manual:

`python pipelines/extract_codes.py`

or

Use LLM to extract codes from troubleshoot file in JSON-format, example given under.
Example:

    {
    "id": "",
    "section": "",
    "page": ,
    "source": "FILE_NAME",
    "symptom": "",
    "alarm_codes": [],
    "alarm_text": "",
    "steps": [
      "Steps to fix the issue": [],
    ]
      },


### Usage

#### First run build vector index

`python pipelines/build_vector_index.py`

#### CLI

`python main.py`

#### GUI

```
npm run dev

# Another terminal
uvicorn app.main:app
```

