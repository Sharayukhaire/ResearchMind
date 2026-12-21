# ResearchMind – AI-Powered Research Intelligence Platform

ResearchMind is an intelligent research platform designed to analyze multiple scientific research papers and surface meaningful insights using AI, NLP, Retrieval-Augmented Generation (RAG), semantic search, and knowledge graph visualization.

> **Project Status:** Initial project setup complete. Application code, authentication, database integration, and AI services have not been implemented yet.

---

## Project Objective

Researchers and students often need to read, compare, and synthesize information across dozens of scientific papers. ResearchMind aims to streamline that workflow by providing:

- **Multi-paper ingestion & parsing** for scientific PDFs
- **Semantic search & RAG-based Q&A** grounded in uploaded research papers
- **Automated insight extraction** (summaries, key findings, methodologies, limitations, and comparisons)
- **Interactive knowledge graphs** illustrating relationships between concepts, authors, methods, and papers

---

## Technology Stack

| Layer | Technology |
| --- | --- |
| **Frontend** | React.js, Tailwind CSS |
| **Main Backend** | Java 21, Spring Boot |
| **AI Service** | Python, FastAPI |
| **Database** | MySQL |
| **Vector Search** | FAISS |
| **Embeddings** | Sentence Transformers |
| **LLM** | Gemini API |
| **Visualization** | React Flow |

---

## Project Structure

The repository is structured as a multi-service workspace where the frontend, main backend, and AI service remain completely independent:

```text
ResearchMind/
├── frontend/          # React.js + Tailwind CSS user interface
├── backend/           # Java 21 + Spring Boot REST API, auth, DB & business logic
├── ai-service/        # Python + FastAPI service for PDF parsing, NLP, embeddings & RAG
├── dataset/           # Local storage for research paper PDFs (git-ignored) and metadata
├── docs/              # Architecture overview, diagrams, API docs & technical notes
├── .gitignore         # Exclusion rules for Java, Python, React, IDEs, secrets & PDFs
└── README.md          # Project overview and documentation
```

---

## High-Level Architecture

1. **`frontend/`** communicates only with **`backend/`** over REST APIs.
2. **`backend/`** handles authentication, user management, MySQL persistence, file orchestration, and business logic, calling **`ai-service/`** internally for AI/NLP workloads.
3. **`ai-service/`** processes PDFs, generates Sentence Transformer embeddings, manages FAISS vector indices, extracts structured entities/relationships for the knowledge graph, and calls the Gemini API for RAG and synthesis.

For a detailed diagram and breakdown of responsibilities, see [docs/architecture.md](docs/architecture.md).

---

## Security & Privacy Rules

- **Never commit secrets**: Store API keys (e.g., Gemini API key), database credentials, and JWT secrets in environment variables or local git-ignored files.
- **Never commit private PDFs**: All PDFs placed under `dataset/` are excluded by `.gitignore`.
- **Keep services decoupled**: Each service (`frontend/`, `backend/`, `ai-service/`) will maintain its own dependency manifest, configuration, and environment variables.

---

## 25-Day Development Roadmap (Planned)

> High-level target plan to prioritize working functionality over unnecessary complexity.

1. **Phase 1 – Setup & Architecture** *(Current)*: Repository structure, documentation, and `.gitignore`.
2. **Phase 2 – Service Foundations**: Scaffold React (`frontend/`), Spring Boot (`backend/`), and FastAPI (`ai-service/`) apps with health checks and MySQL schema.
3. **Phase 3 – Auth & Paper Management**: User authentication, PDF upload pipeline, and paper metadata CRUD.
4. **Phase 4 – AI Ingestion & Semantic Search**: PDF text extraction, chunking, Sentence Transformers embeddings, and FAISS indexing.
5. **Phase 5 – RAG & Multi-Paper Insights**: Gemini-powered Q&A with citations and structured paper summaries/comparisons.
6. **Phase 6 – Knowledge Graph & UI Polish**: Entity/relation extraction and interactive React Flow visualization.
7. **Phase 7 – Testing & Deployment Prep**: Integration verification, edge-case handling, and portfolio documentation.

---

## Documentation

- [Architecture Overview](docs/architecture.md)
- [Frontend Service Notes](frontend/README.md)
- [Backend Service Notes](backend/README.md)
- [AI Service Notes](ai-service/README.md)
- [Dataset Guidelines](dataset/README.md)
