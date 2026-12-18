# Hi, I'm Kristián Ragančík 👋

Software & AI Developer based in **Košice, Slovakia**, focused on building reliable web applications, on-premise AI systems, and reproducible NLP/ML pipelines with emphasis on **clean architecture, automated testing, and application security**.

---

## Featured Projects

| Project | What it does | Stack & Highlights |
|---|---|---|
| [**EU Compliance AI Advisor**](https://github.com/KrColab/eu-compliance-ai-advisor) | On-premise Multi-Agent RAG system for EU AI Act & GDPR compliance | `Python` `LangGraph` `Ollama` `FAISS` `BM25` — RBAC/DLP isolation, prompt-injection & jailbreak defenses, AST safe tools, `pytest` + CI |
| [**ApexBuild — Ontology RAG**](https://github.com/KrColab/apexbuild-ontology-rag) | On-premise Hybrid RAG combining an OWL 2 ontology with technical PDFs and local LLMs | `Python` `FastAPI` `Ollama` `OWL` `Docker` — XML delimiter escaping against prompt injection, deterministic empty-context guardrail, SSE streaming, `pytest` + CI |
| [**Jack's Burger Delivery**](https://github.com/KrColab/jacks-burger) · [Live](https://jacksburger.sk/) | Production ordering platform, role-based Admin PWA, and thermal receipt printing | `JavaScript` `Firebase` `PWA` `Web Bluetooth` — App Check (reCAPTCHA Enterprise), role separation, ESC/POS BLE printing, cookie-free GDPR analytics |
| [**Slovak News Clustering**](https://github.com/KrColab/slovak-news-clustering) | Reproducible NLP benchmark comparing TF-IDF + KMeans vs. transformer embeddings + UMAP/HDBSCAN on SMESum | `Python` `scikit-learn` `UMAP` `HDBSCAN` `MLflow` — 10-seed stability evaluation, prefix ablation, `uv`, `pytest` + CI |
| [**Flask Student API**](https://github.com/KrColab/flask-student-api) | Hardened REST API for student filtering, validated updates, and linear-regression score prediction | `Python` `Flask` `Gunicorn` `NumPy` — allowlisted `PATCH` updates, atomic JSON persistence, security headers, `pytest` + CI |

---

## Core Tech Stack

- **Backend & APIs:** Python, FastAPI, Flask, Gunicorn, REST, Server-Sent Events (SSE), Pydantic
- **AI, NLP & Data:** Hybrid RAG, LangGraph, OWL/RDF Ontologies, Ollama (Local LLMs), scikit-learn, UMAP, HDBSCAN, NumPy, MLflow
- **Frontend & Cloud:** Vanilla JavaScript (ES Modules), HTML5, CSS3, PWA, Service Workers, Firebase (Firestore, Auth, App Check), Web Bluetooth (BLE)
- **Security & Engineering:** Input validation, prompt-injection/DLP/XSS hardening, Docker, GitHub Actions CI, `pytest`, `ruff`, Git
