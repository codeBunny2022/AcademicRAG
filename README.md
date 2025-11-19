# 🚀 SmartBots: Academic-Grade RAG + Knowledge Graph QA

<p align="center">
<img src="https://img.shields.io/badge/Python-3.11+-blue" alt="Python 3.11+">
<img src="https://img.shields.io/badge/FastAPI-async%20chatbot-009485" alt="FastAPI">
<img src="https://img.shields.io/badge/AWS-Bedrock%20%7C%20Neptune%20%7C%20S3-ff9900" alt="AWS Stack">
<img src="https://img.shields.io/badge/RAG-Hybrid%20Retriever-purple" alt="Hybrid RAG">
<img src="https://img.shields.io/badge/Evaluation-RAGAS%20%2B%20KG-green" alt="Evaluation">
<img src="https://img.shields.io/badge/License-TBD-lightgrey" alt="License TBD">
</p>

> **SmartBots** is a Retrieval-Augmented Generation stack optimized for 8,000+ pages of academic literature. It fuses semantic chunking, a canonical knowledge graph, Bedrock-native embeddings/LLMs, hybrid retrieval (vector + BM25 + KG traversal), and rigorous evaluation to deliver citation-grounded answers with guardrails.

---

## 📚 Table of Contents

* [Why SmartBots?](#-why-smartbots)
* [Core Capabilities](#-core-capabilities)
* [End-to-End Architecture](#-end-to-end-architecture)
* [Data, Retrieval & Generation Flows](#-data-retrieval--generation-flows)
* [Techniques & Guardrails](#-techniques--guardrails)
* [Project Structure & Responsibilities](#-project-structure--responsibilities)
* [Quick Start](#-quick-start)
* [Operational Workflows](#-operational-workflows)
* [Configuration Control](#-configuration-control)
* [API Surface](#-api-surface)
* [Evaluation & Reporting](#-evaluation--reporting)
* [AWS Deployment Blueprint](#-aws-deployment-blueprint)
* [Observability & Resilience](#-observability--resilience)
* [Contributing](#-contributing)
* [FAQ & Support](#-faq--support)

---

## 💡 Why SmartBots?

| Pain Point | Traditional Stack | SmartBots Advantage |
|------------|------------------|---------------------|
| Academic corpora are dense and cross-referential | Flat vector stores lose relational context | Hybrid KG + vector search preserves citations, entities, relations |
| Retrieval drifts without guardrails | Single retriever pipelines hallucinate | τ/θ thresholds, reranking, and fact-consistency checks |
| Evaluation of RAG is slow/manual | Ad-hoc metrics | Automated RAGAS + KG precision/recall + ablations |
| Deployment needs orchestration | Glue code & scripts | Step Functions-driven pipelines with Lambda microservices |

**Result:** multi-hop, citation-backed answers with <3 s median latency, reproducible metrics, and cloud-ready orchestration.

---

## 🏆 Core Capabilities

* 🔍 **Hybrid Retrieval Plane** – Titan embeddings + FAISS + BM25 + KG traversal + reranking.
* 🧠 **Knowledge Graph Plane** – Entity/relation extraction, Leiden community detection, Neptune-backed subgraph lookups.
* 🗂️ **Semantic Data Plane** – Buffered chunking, context-aware windowing, rapid ingestion from S3/local corpora.
* 🗣️ **Generation Plane** – Bedrock Claude/Titan with conversation memory, hallucination guardrails, inline citations.
* 📊 **Evaluation Plane** – RAGAS (correctness, semantic similarity), KG precision/recall, multi-hop QA F1, ablation harness.
* ☁️ **MLOps Plane** – AWS Step Functions orchestrating ingestion → indexing → evaluation, metrics pumping to CloudWatch/S3.

---

## 🧭 End-to-End Architecture

```mermaid
flowchart LR
  subgraph DataPlane[Data Plane]
    S3[S3 Corpus] --> Chunker
    Chunker[Semantic Chunker] --> Embedder[Titan Embeddings]
    Embedder --> KB[Bedrock Knowledge Base]
    Embedder --> FAISS[FAISS Cache]
  end

  subgraph GraphPlane[Graph Plane]
    Extractor[Entity & Relation Extraction]
    Extractor --> CanonicalGraph[NetworkX Canonical Graph]
    CanonicalGraph --> Neptune[(Amazon Neptune)]
  end

  subgraph RetrievalPlane[Retrieval Plane]
    KB --> HybridRetriever[Hybrid Retriever]
    FAISS --> HybridRetriever
    BM25[BM25 + τ Filtering] --> HybridRetriever
    Neptune --> HybridRetriever
    HybridRetriever --> Reranker[Cross-Encoder Reranker]
  end

  subgraph GenerationPlane[Generation Plane]
    Reranker --> Guardrails[Hallucination Guardrails]
    Guardrails --> BedrockLLM[Bedrock LLMs]
    BedrockLLM --> Citations[Cited Answer Stream]
  end

  subgraph EvaluationPlane[Evaluation Plane]
    Citations --> RAGAS[RAGAS + KG Metrics]
    RAGAS --> Reports[CloudWatch & S3 Reports]
  end

  subgraph MLOpsPlane[MLOps Plane]
    StepFn[AWS Step Functions] --> Lambda[Lambda Microservices]
    Lambda --> Chunker
    Lambda --> HybridRetriever
    Lambda --> RAGAS
  end
```

---

## 🔁 Data, Retrieval & Generation Flows

### Ingestion → Indexing → Graph Publication

```mermaid
sequenceDiagram
  participant S3 as S3 Bucket
  participant Loader as scripts/build_vector_index.py
  participant Chunk as smartbots.data.chunking
  participant Embed as smartbots.aws.bedrock
  participant Cache as smartbots.rag.vector_store
  participant Graph as smartbots.data.graph_builder
  participant Neptune as smartbots.aws.neptune

  S3->>Loader: Pull raw documents / metadata
  Loader->>Chunk: Buffered semantic segmentation + overlap control
  Chunk-->>Loader: Chunk batches (+ provenance)
  Loader->>Embed: Titan embedding requests w/ retries
  Embed-->>Cache: Write to FAISS cache + Bedrock KB
  Loader->>Graph: Entity & relation extraction
  Graph->>Neptune: Sync canonical subgraphs + communities
  Loader-->>S3: Persist ingestion checkpoints
```

### Retrieval-Augmented Answering

```mermaid
sequenceDiagram
  participant User
  participant API as smartbots.api.server
  participant Config as smartbots.config loader
  participant Hybrid as smartbots.rag.retriever
  participant Rerank as smartbots.rag.reranker
  participant LLM as Bedrock Claude/Titan
  participant Eval as smartbots.evaluation.metrics

  User->>API: POST /chat {question}
  API->>Config: Resolve τ/θ, Top-K, reranker size
  API->>Hybrid: Vector + BM25 + KG traversal
  Hybrid-->>API: Candidate passages + graph context
  API->>Rerank: Cross-encoder scoring, citation ordering
  Rerank->>LLM: Prompt w/ conversation buffer + guardrails
  LLM-->>API: Answer + citation IDs + confidence
  API->>Eval: Optional online RAGAS/RQ checks
  API-->>User: Streaming response w/ references
```

---

## 🛡️ Techniques & Guardrails

* **Semantic Chunking** – Buffered sliding windows w/ adaptive overlap to respect academic paragraph boundaries.
* **Hybrid Retrieval** – Weighted fusion of cosine similarity, BM25, KG hop scores; τ/θ thresholds prune low-signal hits.
* **Graph-Aware Re-ranking** – Community-aware reranker (Leiden) prioritizes passages bridging multi-hop entities.
* **Hallucination Guardrails** – Strict citation alignment, context window sanity checks, Bedrock inference guardrails.
* **Conversation Buffering** – Rolling dialogue memory with speaker roles and token budgets enforced via `smartbots.utils.tokenization`.
* **Evaluation Automation** – RAGAS correctness/relevance + KG precision/recall + significance testing vs. BM25 baseline.

---

## 🗂️ Project Structure & Responsibilities

| Path | Ownership Highlights |
|------|----------------------|
| `configs/default.yaml` | Single source of truth for chunk sizes, τ/θ thresholds, hybrid weights, reranker sizes, prompt templates, evaluation knobs, AWS resource IDs. |
| `src/smartbots/config.py` | Typed loader + env/CLI overrides, validation, and lazy caching for all services. |
| `src/smartbots/utils/logging.py` | Structured Rich/Woodchipper logger, request-scoped contexts, CloudWatch-friendly formatting. |
| `src/smartbots/utils/text.py` | Normalization, deduplication, academic citation cleaning. |
| `src/smartbots/utils/tokenization.py` | Token counting + conversation window management. |
| `src/smartbots/data/ingestion.py` | S3/local loaders, checkpointing, doc metadata plumbing. |
| `src/smartbots/data/chunking.py` | Buffered semantic chunking, dynamic overlap, heuristics for headings/citations. |
| `src/smartbots/data/graph_builder.py` | Entity/relation extraction, NetworkX canonical graph, Leiden community detection, export to Neptune. |
| `src/smartbots/aws/bedrock.py` | Titan embeddings + Claude/Titan inference clients, retry/backoff, metrics hooks. |
| `src/smartbots/aws/neptune.py` | Connection helpers, SPARQL/Gremlin wrappers, subgraph queries. |
| `src/smartbots/aws/step_functions.py` | State-machine trigger helpers for ingestion/index/eval workflows. |
| `src/smartbots/rag/vector_store.py` | FAISS index adapter, disk persistence, Bedrock KB sync. |
| `src/smartbots/rag/graph_store.py` | Graph neighborhood search, community sampling, KG context builders. |
| `src/smartbots/rag/retriever.py` | Hybrid retriever fusion logic, Top-K filtering, τ cutoffs, score calibration. |
| `src/smartbots/rag/reranker.py` | Cross-encoder reranker, multi-hop prioritization, citation ranking. |
| `src/smartbots/rag/pipeline.py` | Orchestrates retrieval + generation + guardrails + conversation buffer. |
| `src/smartbots/api/server.py` | FastAPI app, streaming responses, `/chat` endpoint, health checks. |
| `src/smartbots/evaluation/*.py` | RAGAS integrations, KG quality metrics, ablation harnesses. |
| `scripts/build_vector_index.py` | CLI ingestion/index pipeline with S3 + FAISS + Neptune sync. |
| `scripts/run_evaluation.py` | Batch evaluation + Bayesian HPO (via `configs/hpo.yaml`). |
| `infra/step_functions_workflow.json` | Reference ASL for ingest → index → evaluate automation. |

---

## ⚡ Quick Start

```bash
# 1. Install Poetry (skip if already installed)
pip install poetry

# 2. Install project dependencies
cd /home/chirag/Documents/Projects/SmartBots
poetry install

# 3. Bootstrap spaCy transformer (one-time)
poetry run python -m spacy download en_core_web_trf

# 4. Configure environment
export AWS_PROFILE=research
export SMARTBOTS_CONFIG=/home/chirag/Documents/Projects/SmartBots/configs/default.yaml

# 5. Smoke-test unit suite + lint
poetry run pytest
poetry run ruff check src scripts
```

**Prerequisites**

* Python 3.11+
* AWS account w/ Bedrock, S3, Neptune, Step Functions access
* Titan embeddings + Claude/Titan foundation models enabled
* spaCy model `en_core_web_trf`

---

## 🚀 Operational Workflows

### Build or Refresh Vector Index + Knowledge Graph

```bash
poetry run python scripts/build_vector_index.py \
  --bucket scholar-corpus \
  --prefix raw_text/ \
  --persist-cache \
  --neptune-endpoint https://<cluster-endpoint>
```

* Downloads/streams corpus from S3 (or local fallback).
* Runs buffered semantic chunking and metadata tagging.
* Calls Titan embeddings via Bedrock → syncs to FAISS + Bedrock KB.
* Publishes triples + communities to Neptune.
* Stores checkpoints in S3 for resumable ingestion.

### Run the FastAPI Chat Endpoint

```bash
poetry run uvicorn smartbots.api.server:app --reload --port 8080
```

* `POST /chat` – question payload → streaming answer + citations + KG snippets.
* `GET /healthz` – subsystem readiness (Bedrock, FAISS, Neptune, config loader).

### Batch Evaluation & Ablations

```bash
poetry run python scripts/run_evaluation.py \
  --ground-truth data/gt/qa_pairs.json \
  --runs 5 \
  --search-space configs/hpo.yaml  # optional Bayesian HPO
```

* Computes RAGAS metrics (faithfulness, answer correctness, semantic similarity).
* Measures KG precision/recall for extracted triples.
* Runs multi-hop QA F1 vs. BM25-only baseline.
* Emits CSV + JSONL reports to `data/eval_runs/` and S3 (if configured).

---

## ⚙️ Configuration Control

All tunables live in `configs/default.yaml`. Highlights:

```yaml
chunking:
  window: 750
  overlap: 120
  buffer_tokens: 40
retrieval:
  top_k: 30
  tau: 0.35
  theta: 0.15
  blend: { vector: 0.55, bm25: 0.25, graph: 0.20 }
reranker:
  model: cross-encoder/ms-marco-MiniLM-L-6-v2
  keep_k: 8
generation:
  model_id: anthropic.claude-v3-sonnet
  temperature: 0.2
  guardrails:
    enforce_citations: true
evaluation:
  ragas:
    runs: 5
aws:
  bedrock_region: us-east-1
  neptune_cluster_arn: arn:aws:neptune:...
```

Override any field via environment variables (`SMARTBOTS__RETRIEVAL__TOP_K=40`) or CLI flags on scripts.

---

## 🌐 API Surface

| Method & Path | Description | Sample |
|---------------|-------------|--------|
| `POST /chat` | Main QA endpoint. Input: `{ "question": "...", "conversation_id": "..." }`. Returns streaming answer chunks with citations + metadata. | `curl -N -X POST http://localhost:8080/chat -H 'Content-Type: application/json' -d '{"question":"Summarize the main theorem linking KG subgraphs and embeddings."}'` |
| `GET /healthz` | Reports availability of Bedrock, FAISS cache, Neptune, configuration, and ingestion checkpoints. | `curl http://localhost:8080/healthz` |

Responses include:

```json
{
  "answer": "According to [CIT-42] ...",
  "citations": [
    {"id": "CIT-42", "source": "paper_xyz.pdf", "page": 12, "score": 0.91}
  ],
  "graph_context": {
    "entities": ["Transformer Models", "Knowledge Graph Embeddings"],
    "relations": ["refines", "extends"]
  },
  "latency_ms": 2480
}
```

---

## 📈 Evaluation & Reporting

* **RAGAS Integration (`src/smartbots/evaluation/ragas_eval.py`)** – faithfulness, answer correctness, context relevance, semantic similarity.
* **KG Metrics (`src/smartbots/evaluation/metrics.py`)** – precision/recall for extracted triples vs. ground-truth graph.
* **Ablations (`src/smartbots/evaluation/ablation.py`)** – toggles BM25, KG, reranker, guardrails to isolate impact.
* **Bayesian HPO** – `scripts/run_evaluation.py --search-space configs/hpo.yaml` explores chunk sizes, τ/θ, reranker keep_k.
* **Reporting** – Metrics logged to stdout (Rich tables), JSONL/CSV artifacts, S3 uploads, optional CloudWatch dashboards.

---

## ☁️ AWS Deployment Blueprint

1. **Provision AWS Resources**
   * S3 buckets: `scholar-corpus`, `smartbots-artifacts`.
   * Bedrock Knowledge Base + Titan embedding access + Claude/Titan generation models.
   * Amazon Neptune cluster (SPARQL/Gremlin endpoint).
   * IAM roles: ingestion Lambda, Step Functions state machine, Bedrock access.
2. **Deploy Workflow**
   * Customize `infra/step_functions_workflow.json`.
   * `scripts/deploy_step_functions.py --state-machine-name smartbots-rag-pipeline`.
3. **Automate Triggers**
   * S3 event notifications → Lambda ingestion → Step Functions.
   * CloudWatch Events cron for evaluation sweeps.
4. **Observability**
   * CloudWatch metrics for ingestion throughput, Bedrock latency, FAISS cache size, evaluation scores.
   * Structured logs (JSON) shipped from FastAPI + Lambdas.

---

## 👀 Observability & Resilience

* **Structured Logging** – `smartbots.utils.logging` emits JSON logs with request IDs, retrieval mix weights, latency breakdowns.
* **Guarded Retries** – Bedrock + Neptune clients use exponential backoff + jitter.
* **Circuit Breakers** – Retriever halts low-confidence answers if Top-K < τ.
* **Degraded Mode** – API starts without Bedrock/Neptune; responds with informative placeholders for quick smoke tests.
* **Health Checks** – `/healthz` reports component status, ingestion checkpoints, model warmup.
* **Testing** – `poetry run pytest`, `poetry run ruff check src scripts`.

---

## 🤝 Contributing

1. Fork → create feature branch (`git checkout -b feature/hybrid-tuning`).
2. Keep documentation + config in sync with code changes.
3. Add/extend tests and RAGAS benchmarks where relevant.
4. Run `poetry run pytest` + `poetry run ruff check src scripts`.
5. Open PR with before/after metrics or sample outputs.

PRs improving retrieval quality, graph coverage, or evaluation automation are especially welcome.

---

## ❓ FAQ & Support

* **How big can corpora be?** Chunker + FAISS scaling has been validated on ~8k documents, but Step Functions pipeline is horizontally scalable via sharded Lambda batches.
* **Can I swap Bedrock models?** Yes — update `generation.model_id` in `configs/default.yaml`; Titan/Claude are tested.
* **Need UI?** A React/Streamlit frontend is on the roadmap (see _Next Steps_).
* **Troubleshooting** – Check `/healthz`, CloudWatch logs, `data/checkpoints/`, or rerun ingestion with `--resume-from`.

---

<p align="center"><b>SmartBots</b> — Academic intelligence with grounded rigor.</p>