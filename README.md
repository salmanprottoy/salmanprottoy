# Md Salman Hossan Prottoy

MSc researcher in Artificial Intelligence at the University of Jyväskylä, Finland, with over four years of software engineering experience. My work centers on explainable AI, grounded LLM interfaces, multi-agent systems, and reliable software infrastructure for AI.

[Portfolio](https://salmanprottoy.vercel.app/) · [ORCID](https://orcid.org/0000-0002-8521-1872) · [Springer paper](https://link.springer.com/chapter/10.1007/978-981-19-2445-3_51) · [LinkedIn](https://linkedin.com/in/salman-prottoy)

## Research Interests

- Explainable AI (XAI) and faithful justifications
- Grounded LLM interfaces and provenance verification
- Interactive multiobjective optimization
- Multi-agent systems
- Software engineering for AI (DataOps and MLOps)

## Research & Publications

**[An LLM-based Conversational Interface for Explainable NIMBUS](https://github.com/salmanprottoy/DESDEO)** (MSc Thesis, University of Jyväskylä)
Multiobjective Optimization Group. Builds a grounded LLM conversational interface in Python and FastAPI for DESDEO's Explainable NIMBUS method. Every explanation draws on computed solver artifacts (KKT and Lagrange multipliers, trade-off matrices, SHAP values, and preference history), checked by a schema verifier with provenance logging. Runs local LLM inference via Ollama on CSC Roihu GPU nodes with a SvelteKit web interface.

**[Approaches for Improving the Performance of Fake News Detection in Bangla: Imbalance Handling and Model Stacking](https://link.springer.com/chapter/10.1007/978-981-19-2445-3_51)** (Springer, ICFIR 2021, LNNS 437) · [Code](https://github.com/salmanprottoy/BSc-Thesis-Imbalance-Handling-and-Model-Stacking)
Analyzed the 50K-instance BanFakeNews dataset (97% majority-class skew) in Python and TensorFlow using NLP methods. SMOTE balancing raised F1 from 67.6% to 93.1%; stacked generalization reached 79.1%. Received the Vice Chancellor's Award at American International University-Bangladesh (March 2023).

## Open-Source AI & Systems Projects

**[Kestrel](https://github.com/salmanprottoy/kestrel)** (Apache-2.0, v0.1.0)
Eval-first agentic RAG and Model Context Protocol (MCP) platform built with Python, FastAPI, FastMCP, LangGraph, Next.js 15, and PostgreSQL 17 (`pgvector` `halfvec` HNSW + full-text Reciprocal Rank Fusion). Measured locally and in `kind`: 3.12 ms p95 warm hybrid search, 49.92% smaller HNSW index, zero sequential scans on 10,200 rows, 100% abstention accuracy and 0.8833 faithfulness across 54 cases, zero PII leaks across 22 OpenTelemetry traces, four-layer CI evaluation and prompt-injection red-team gates, a `kind`-verified Helm chart, and validated AWS Terraform modules.

**[Stratum](https://github.com/salmanprottoy/stratum)** (Apache-2.0, v0.2.0)
Event-driven, multi-tenant document ingestion and hybrid search backend pairing a Go ingest API and Python AI worker with PostgreSQL (`pgvector` `halfvec`), a transactional outbox (`FOR UPDATE SKIP LOCKED`), Kafka or Azure Service Bus, SHA-256 tenant isolation, claim-token UUID worker fencing, an external stale-lease sweeper, dead-letter queues, and OpenTelemetry trace propagation. Verified locally and on `kind`/KEDA (autoscaling 1 to 5 to 1 worker pods across a 42,559-iteration k6 spike with 0.00% failed requests; hybrid search 90.0% Hit@1, 0.950 MRR@10, 0.857 nDCG@10) with multi-arch Trivy-scanned attested GHCR images. Live Azure AKS deployment remains gated on credentials.

**[BabelGate](https://github.com/salmanprottoy/babelgate)** (Apache-2.0, v0.1.0)
Evidence-gated multilingual (`en`/`fi`/`bn`) LLM post-training and serving benchmark harness in Python (PyTorch, Transformers, TRL, PEFT, `vLLM`, `lm-eval`, `safetensors`). Enforces sequential Gate 0 to Gate 3 checks (prompt masking, DPO non-collapse, sampled decontamination, SHA-256 release probes) and an artifact-driven model card CI drift check. On 200 Belebele passages per language, Qwen3-8B showed 5.91x Bangla tokenizer fertility versus 1.41x on Gemma-3-4B-it. Pilot QLoRA SFT and DPO runs passed Gates 0 to 3 on an NVIDIA L4 GPU with zero scorable drift; native FP8 `vLLM` serving reached 407.63 tok/s (1.66x vs `bf16`) and cut p95 inter-token latency by 40.0%. Full Global-MMLU runs and live GPU Helm deployment remain pending.

## Selected Engineering & Industry Work

**[Forest Fire Management Multi-Agent System](https://github.com/mushfiqulIslam/ForestFireMAS)**
Multi-agent coordination prototype for forest fire detection, monitoring, and response workflows using JADE, Java, Python, CrewAI, and local LLM inference via Ollama.

**[Picky: Berry-Picking Assistant](https://github.com/khawajaawais1/picky-berry-assistant)**
Wild-berry foraging platform combining YOLO11 (ONNX) detection, XGBoost yield prediction, and OWL/SPARQL ontology reasoning. Built the TypeScript/React Native (Expo) app with MapLibre and GPS tracking, the React/Vite operator console, the NestJS API on PostgreSQL/PostGIS, and the Jest/GitHub Actions CI workflows.

**Production RAG platform** (Brand Cloud Inc., Tokyo, remote; Sep 2023 to Jun 2026)
Built a document-QA platform with LangChain, document ingestion pipelines, ChromaDB vector retrieval, multi-LLM integration, Redis response caching, and Docker containerization. Delivered full-stack TypeScript/React/Next.js products, zero-downtime PostgreSQL migrations on Amazon RDS, and GitHub Actions CI/CD pipelines.

**Multi-tenant travel platform APIs** (W3 Engineers Limited, Dhaka; Nov 2021 to Aug 2023)
Designed and built a large share of the REST and GraphQL endpoints in Go and Node.js across dozens of domains, asynchronous data ingestion pipelines on AWS (Amazon SQS), and backend migrations from Django to Go.

## Technical Stack

- **Languages:** Python, TypeScript, JavaScript, Go, SQL, Java, C/C++
- **AI / ML & Research:** LLMs, RAG, Explainable AI, Multi-Agent Systems, LangGraph, LangChain, CrewAI, FastMCP / MCP, Ollama, vLLM, QLoRA / DPO, PyTorch, Transformers, TRL, PEFT, TensorFlow, YOLO11, XGBoost, NLP, Vector Search, OWL/SPARQL
- **Frameworks & APIs:** FastAPI, Node.js, Express.js, NestJS, Django, React, Next.js 15, SvelteKit, Vue.js, REST, GraphQL
- **Data & Vector Stores:** PostgreSQL (`pgvector`, PostGIS, Amazon RDS), Redis, ChromaDB, OpenSearch, MongoDB, DynamoDB, MySQL, Kafka
- **Infrastructure & Observability:** AWS (EC2, Lambda, RDS, SQS, EFS), Docker, Kubernetes, Helm, KEDA, Terraform, OpenTelemetry, Prometheus, Grafana, Jaeger, GitHub Actions, CI/CD, Nginx, Vercel, k6, Pytest, Jest
