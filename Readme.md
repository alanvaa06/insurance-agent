<div align="center">

# Insurance Claims Processing Agent

**Automated, policy-grounded adjudication of auto-repair insurance claims with LangGraph, RAG and an auditable decision trail.**

[![CI](https://github.com/alanvaa06/insurance-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/alanvaa06/insurance-agent/actions/workflows/ci.yml)
[![Hugging Face Space](https://img.shields.io/badge/%F0%9F%A4%97%20Live%20demo-Hugging%20Face%20Space-ffcc4d)](https://huggingface.co/spaces/alanvaa/insurance-claims-agent)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
![Python](https://img.shields.io/badge/python-3.11%2B-3776ab?logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1.1-1c3c3c?logo=langchain&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-1.58-ff4b4b?logo=streamlit&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-1.5-ff6446)
![OpenAI](https://img.shields.io/badge/OpenAI-gpt--4o--mini-412991?logo=openai&logoColor=white)

[How it works](#how-it-works) · [Quick start](#quick-start) · [Test](#test) · [Configuration](#configuration) · [Deployment](#deployment) · [Project layout](#project-layout)

</div>

---

A LangGraph workflow parses and validates a claim, checks policy coverage, retrieves relevant policy
text (RAG over a policy PDF with ChromaDB), asks an LLM for a policy-grounded recommendation, and
produces a final decision: **Approved**, **Denied**, **Requires review**, or **Invalid**.

> **Live demo:** [huggingface.co/spaces/alanvaa/insurance-claims-agent](https://huggingface.co/spaces/alanvaa/insurance-claims-agent) — runs in demo mode, no API key required.

## Key features

- **Deterministic where it can be, LLM where it must be.** Mechanical steps are plain Python (predictable, free, unit-testable); only query generation and the recommendation call the LLM.
- **Policy-grounded decisions.** The recommendation is APPROVE / DENY grounded only in passages retrieved from the policy PDF.
- **Cost-aware routing.** Claims with no active coverage are denied without spending LLM calls.
- **Manual-review threshold.** Claims at or above `HIGH_AMOUNT_THRESHOLD` are flagged for review.
- **Audit trail.** Every finalized decision is appended to `logs/decisions.jsonl`.
- **Demo mode.** With no API key (or `DEMO_MODE=true`), the app uses local keyword retrieval and a rule-based adjudicator, so it runs with no secrets.
- **Offline test suite.** The LLM and vector store are faked; tests need no network and no key.

## How it works

The workflow is a state machine:

```mermaid
flowchart LR
    P[parse] --> V[validate]
    V -->|"invalid"| I([Invalid])
    V -->|"valid"| C[coverage_check]
    C -->|"not covered"| F[finalize]
    C -->|"covered"| Q["generate_queries (LLM)"]
    Q --> R["retrieve_policy (RAG)"]
    R --> M["recommend (LLM)"]
    M --> PC[price_check]
    PC --> F
    F --> D([Decision])
```

| Step | Type | What it does |
|------|------|--------------|
| parse | deterministic | Normalizes claim JSON (handles several field-name schemas) |
| validate | deterministic | Required fields present, amount > 0 |
| coverage_check | deterministic | Looks up the policy in `data/coverage_data.csv` (dues, coverage window) |
| generate_queries | LLM | Builds policy search queries |
| retrieve_policy | RAG | Pulls relevant passages from the policy index |
| recommend | LLM | APPROVE / DENY grounded only in retrieved policy text |
| price_check | deterministic | Flags claims at/above `HIGH_AMOUNT_THRESHOLD` for review |
| finalize | deterministic | Combines signals into the final decision |

**Decision precedence in `finalize`:** coverage `NOT_COVERED` → Denied; high amount → Requires review;
recommendation DENY → Denied; otherwise → Approved.

The rendered graph is in [`graph.png`](graph.png) (regenerate with `scripts/generate_graph.py`).

## Quick start

**Prerequisites:** Python 3.11+, an OpenAI API key (without one the app runs in demo mode), Docker (optional).

```bash
git clone https://github.com/alanvaa06/insurance-agent.git
cd insurance-agent

python -m venv .venv
# Windows
.venv\Scripts\activate
# Linux/macOS
source .venv/bin/activate

pip install -r requirements.txt

cp .env.example .env   # then add your OPENAI_API_KEY
```

Run the app:

```bash
streamlit run app/main.py
```

Open http://localhost:8501. Enter a claim manually or upload a claim JSON (see [`test_cases/`](test_cases/) for examples).

## Test

The suite runs with no network and no API key (the LLM and vector store are faked):

```bash
pip install pytest pytest-cov
pytest
```

End-to-end tests in `tests/test_graph_routing.py` assert the five shipped test cases produce the
decisions in [`test_cases/test_case_expected_results.png`](test_cases/test_case_expected_results.png).
CI runs `ruff check .` and the test suite on Python 3.11 and 3.12.

## Configuration

All settings come from environment variables (see [`.env.example`](.env.example)):

| Variable | Default | Purpose |
|----------|---------|---------|
| `OPENAI_API_KEY` | (required for live mode) | OpenAI key |
| `OPENAI_BASE_URL` | `https://api.openai.com/v1` | API base (override for proxies) |
| `MODEL_NAME` | `gpt-4o-mini` | Chat model |
| `EMBEDDING_MODEL` | `text-embedding-3-small` | Embedding model |
| `CHROMA_PERSIST_DIR` | `./chroma_db` | ChromaDB persistence directory |
| `CHROMA_COLLECTION` | `insurance_policies` | ChromaDB collection name |
| `HIGH_AMOUNT_THRESHOLD` | `10000` | Amount that triggers manual review |
| `LLM_TIMEOUT_SECONDS` | `30` | Per-request LLM timeout |
| `LLM_MAX_RETRIES` | `2` | Bounded automatic LLM retries |
| `POLICY_PDF_PATH` | `./data/policy.pdf` | Policy document to index |
| `COVERAGE_CSV_PATH` | `./data/coverage_data.csv` | Coverage table |
| `DEMO_MODE` | auto (on when no API key) | Force demo mode on or off |

## Deployment

- Hugging Face Space (demo, no secrets): [deploy/huggingface/DEPLOY.md](deploy/huggingface/DEPLOY.md)
- AWS EC2: [AWS_EC2_Deployment_Steps.md](AWS_EC2_Deployment_Steps.md)
- Docker Hub image: [Docker_HUB_TO_Instance.md](Docker_HUB_TO_Instance.md)
- Local Docker:

```bash
docker build -t insurance-agent .
docker run -p 8501:8501 --env-file .env insurance-agent
```

## Project layout

```
app/
  agent/        workflow graph, tools, coverage, prompts, state, llm factory
  database/     ChromaDB vector store
  utils/        config, logging, audit
data/           policy.pdf, coverage_data.csv
scripts/        generate_graph.py (renders graph.png)
tests/          pytest suite
test_cases/     sample claims + expected results
deploy/         Hugging Face Space packaging
```

## Tech stack

Streamlit · LangChain / LangGraph · OpenAI SDK · ChromaDB · pypdf · pydantic · python-dotenv · pytest · ruff

## License

[MIT](LICENSE) © 2026 Alan Vazquez

---

<div align="center">

**Author:** Alan Vazquez, CFA ([@alanvaa06](https://github.com/alanvaa06))

</div>
