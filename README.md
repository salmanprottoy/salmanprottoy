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

## Selected Software & Engineering

**[Forest Fire Management Multi-Agent System](https://github.com/mushfiqulIslam/ForestFireMAS)**
Multi-agent coordination prototype for forest fire detection, monitoring, and response workflows using JADE, Java, Python, CrewAI, and local LLM inference via Ollama.

**[Picky: Berry-Picking Assistant](https://github.com/khawajaawais1/picky-berry-assistant)**
Wild-berry foraging platform combining YOLO11 (ONNX) detection, XGBoost yield prediction, and OWL/SPARQL ontology reasoning. I built the TypeScript/React Native (Expo) app with MapLibre and GPS tracking, the React/Vite operator console, the NestJS API on PostgreSQL/PostGIS, and the Jest/GitHub Actions CI workflows.

**Production RAG platform** (Brand Cloud Inc., Tokyo, remote; Sep 2023 to Jun 2026)
Built a document-QA platform with LangChain, document ingestion pipelines, ChromaDB vector retrieval, multi-LLM integration, Redis response caching, and Docker containerization. Also delivered full-stack TypeScript/React/Next.js products, zero-downtime PostgreSQL migrations on Amazon RDS, and GitHub Actions CI/CD pipelines.

**Multi-tenant travel platform APIs** (W3 Engineers Limited, Dhaka; Nov 2021 to Aug 2023)
Designed and built a large share of the REST and GraphQL endpoints in Go and Node.js across dozens of domains, asynchronous data ingestion pipelines on AWS (Amazon SQS), and backend migrations from Django to Go.

## Technical Stack

- **Languages:** Python, TypeScript, JavaScript, Go, SQL, Java, C/C++
- **AI / ML & Research:** LLMs, RAG, Explainable AI, Multi-Agent Systems, LangChain, CrewAI, Ollama, TensorFlow, YOLO11, XGBoost, NLP, Vector Search, OWL/SPARQL
- **Frameworks & APIs:** FastAPI, Node.js, Express.js, NestJS, Django, React, Next.js, SvelteKit, Vue.js, REST, GraphQL
- **Data & Vector Stores:** PostgreSQL (PostGIS, Amazon RDS), Redis, ChromaDB, OpenSearch, MongoDB, DynamoDB, MySQL
- **Infrastructure & Testing:** AWS (EC2, Lambda, RDS, SQS, EFS), Docker, GitHub Actions, CI/CD, Nginx, Vercel, Pytest, Jest
