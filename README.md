# Legal-Bot
Nyaya-Sahayak, Governance & Access to Justice: Building an AI workflow that makes Indian law accessible

# Nyaya Sahayak - AI Legal Assistant for India

**An AI-powered multi-agent system that makes Indian criminal law and government welfare access easier to understand. It explains IPC to BNS changes, retrieves similar cases, checks government scheme eligibility, drafts FIRs, and supports multilingual workflows through Sarvam AI.**

![alt text](<Screenshot 2026-06-06 212309.png>)

---

## Architecture

Nyaya Sahayak runs locally with lightweight data files instead of Databricks tables. The active agents load Pandas DataFrames from `data/*.parquet`, build in-memory FAISS indexes for semantic retrieval, and use Groq for routing and answer generation.

![alt text](583755423-24a625db-ae1e-4807-b2c2-24fcadff6bb2.jpeg)

---

## What It Does

**IPC/BNS Comparator** - Three query modes: exact section lookup, semantic search by crime concept through FAISS, and full scenario RAG that retrieves relevant sections before generating a grounded explanation.

**Case Retriever** - Finds similar Indian court judgments from `data/case_summaries.parquet` using sentence-transformer embeddings and FAISS.

**Scheme Eligibility Agent** - Reads the real Kaggle/MyScheme CSV-derived Parquet files, retrieves relevant schemes with FAISS, and uses Groq to explain likely eligibility, benefits, and application steps.

**FIR Drafter** - Collects the required FIR fields conversationally and renders a formatted FIR PDF through ReportLab.

**Language Layer** - Optional Sarvam AI integration for Tamil translation and speech features.

---

## Repository Structure

```text
nyaya-sahayak/
├── app.py                         # FastAPI backend and HTTP endpoints
├── main.py                        # Main orchestrator and agent router
├── requirements.txt
├── app.yaml
├── README.md                      # Original README
├── README_LOCAL.md                # Local Parquet/FAISS README
├── frontend/
│   └── index.html                 # Single-file chat UI
├── data/
│   ├── gov_schemes_kaggle.csv     # Kaggle/MyScheme CSV source
│   ├── gov_myscheme.csv           # Local ingestion copy of the Kaggle CSV
│   ├── gov_schemes.parquet        # Real scheme catalog, 3,400 rows
│   ├── gov_schemes_categories.parquet
│   ├── ipc_bns_mapping.parquet
│   ├── ipc_bns_corpus.parquet
│   └── case_summaries.parquet
├── scheme_bot/
│   ├── scheme_sahayak.py          # CSV to Parquet ingester + SchemeSahayak agent
│   ├── scheme_sahayak_chat.py     # Local scheme chat bot
│   └── run_scheme_benchmark.py    # Local FAISS benchmark script
├── bns_ipc/
│   ├── ipc_bns_comparator.py
│   ├── case_retriever.py
│   └── language.py
├── FIR_drafter/
│   └── fir_drafter.py
└── bns_bot/
    ├── Ingester.py
    └── Retriever.py
```

---

## How to Run

### Prerequisites

- Python 3.11+
- A Groq API key: https://console.groq.com
- Optional Sarvam AI key for Tamil and speech features

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Set environment variables

```bash
export GROQ_API_KEY="gsk_..."
export SARVAM_API_KEY="..."        # optional
export LEGAL_BOT_DATA_DIR="data"   # optional override
export SCHEME_EMBED_LOCAL_ONLY="1" # optional, use cached HF model only
```

On Windows PowerShell:

```powershell
$env:GROQ_API_KEY="gsk_..."
$env:SARVAM_API_KEY="..."
$env:SCHEME_EMBED_LOCAL_ONLY="1"
```

### 3. Build or refresh the scheme Parquet files

The repo now uses the Kaggle CSV at `data/gov_schemes_kaggle.csv` instead of the earlier synthetic scheme data.

```bash
python -c "from scheme_bot.scheme_sahayak import SchemeIngester; SchemeIngester(data_dir='data').run_pipeline()"
```

This writes:

```text
data/gov_schemes.parquet
data/gov_schemes_categories.parquet
```

### 4. Run the FastAPI server

```bash
uvicorn app:app --reload --host 0.0.0.0 --port 8000
```

Open `http://localhost:8000`.

### 5. Run the scheme bot standalone

```bash
python scheme_bot/scheme_sahayak_chat.py
```

The bot loads local Parquet files, builds a FAISS index, and answers scheme questions through Groq.

### 6. Run the scheme benchmark

```bash
python scheme_bot/run_scheme_benchmark.py
```

The benchmark reads local Parquet files, builds a FAISS index, evaluates retrieval and routing, and writes summary metrics to `data/benchmark_summary_scheme.csv`.

---

## Data Sources

| Source | Usage |
|--------|-------|
| Kaggle/MyScheme CSV (`data/gov_schemes_kaggle.csv`) | Government scheme eligibility catalog |
| `nandhakumarg/IPC_and_BNS_transformation` | IPC to BNS section mapping |
| Indian judgments corpus | Similar case retrieval |
| BNS full text | BNS bot ingestion |

---

## Key Design Decisions

**Why local Parquet instead of Databricks?** The datasets are small enough for local Pandas reads and in-memory retrieval. Parquet keeps the files compact and fast without requiring Spark, Delta Lake, or a cluster.

**Why FAISS?** FAISS gives fast semantic retrieval over local sentence-transformer embeddings. It is used by the IPC/BNS comparator, case retriever, and scheme agent.

**Where does RAG happen?** FAISS retrieves relevant records first; Groq then receives those records as grounding context and generates the final explanation or eligibility verdict.

**Why keep CSV ingestion?** The Kaggle scheme CSV is still the source of truth. `SchemeIngester` converts it to the Parquet shape expected by the agents.

---

## Team

Built for the Databricks Hackathon 2026. Updated for local Parquet/FAISS execution.
