# ResearchMind – Architecture Overview

> **Status:** Initial baseline architecture. Implementation has not started yet.

---

## System Architecture

ResearchMind follows a decoupled three-service architecture so each layer can be developed, tested, and scaled independently.

```mermaid
flowchart LR
    User["User (Browser)"]
    FE["frontend/<br/>React.js + Tailwind CSS + React Flow"]
    BE["backend/<br/>Java 21 + Spring Boot REST API"]
    DB[("MySQL<br/>Users, Papers, Metadata,<br/>Graph Nodes & Edges")]
    AI["ai-service/<br/>Python + FastAPI"]
    FAISS[("FAISS<br/>Vector Index")]
    ST["Sentence Transformers<br/>Local Embeddings"]
    LLM["Gemini API<br/>LLM Synthesis & RAG"]
    FILES[("Local File Storage / dataset/<br/>Research PDFs")]

    User --> FE
    FE -->|REST API / JSON| BE
    BE -->|JPA / JDBC| DB
    BE -->|Internal HTTP / REST| AI
    BE -->|Store / Reference PDFs| FILES
    AI -->|Read PDFs| FILES
    AI --> ST
    AI --> FAISS
    AI --> LLM
```

---

## Service Responsibilities & Boundaries

| Component | Technology | Responsibilities | Does NOT Handle |
| --- | --- | --- | --- |
| **`frontend/`** | React.js, Tailwind CSS, React Flow | UI rendering, routing, auth session handling, paper upload UI, search/RAG chat UI, interactive knowledge graph rendering. | Direct database access, direct calls to Gemini API, PDF parsing. |
| **`backend/`** | Java 21, Spring Boot, MySQL | Public REST API gateway, authentication & authorization, user/project/paper CRUD, MySQL persistence, request validation, orchestrating calls to `ai-service/`. | Embedding generation, vector similarity search, prompt orchestration, PDF parsing. |
| **`ai-service/`** | Python, FastAPI, Sentence Transformers, FAISS, Gemini API | PDF text extraction & chunking, embedding generation, FAISS vector indexing & semantic search, RAG pipeline, entity/relation extraction for knowledge graphs. | User authentication, direct frontend traffic, primary relational business records. |
| **`dataset/`** | Local filesystem | Organizing sample/local research paper PDFs and non-sensitive metadata templates during development. | Production object storage. |

---

## Core Data Flows (Planned)

### 1. Paper Ingestion Flow
1. User uploads one or more PDFs via `frontend/`.
2. `backend/` validates the request, persists paper metadata in MySQL, stores the PDF file locally, and notifies `ai-service/`.
3. `ai-service/` extracts text, splits it into chunks, generates embeddings via Sentence Transformers, indexes vectors in FAISS, and returns extracted metadata/status to `backend/`.
4. `backend/` updates paper processing status in MySQL.

### 2. Semantic Search & RAG Q&A Flow
1. User submits a query via `frontend/`.
2. `backend/` verifies user access and forwards the query (with relevant paper IDs/filters) to `ai-service/`.
3. `ai-service/` embeds the query, retrieves top-k relevant chunks from FAISS, constructs a grounded prompt for the Gemini API, and returns the answer with source citations.
4. `backend/` returns the response to `frontend/` (and optionally persists chat history in MySQL).

### 3. Knowledge Graph Flow
1. After ingestion (or on demand), `ai-service/` extracts key concepts, methods, authors, and relationships across selected papers.
2. Structured nodes and edges are returned to `backend/` and stored in MySQL.
3. `frontend/` fetches the graph payload from `backend/` and renders it interactively with React Flow.

---

## Guiding Architectural Principles

- **Independence:** Each service owns its build configuration, dependencies, and environment variables.
- **Single Entry Point:** The frontend interacts exclusively with the Spring Boot backend; `ai-service/` operates as an internal service.
- **Security by Default:** Secrets, API keys, DB credentials, and private PDFs remain outside version control via `.gitignore` and environment variables.
- **Pragmatism for 25-Day Target:** Favor clear, working REST contracts and local FAISS/MySQL storage over premature distributed infrastructure (e.g., message queues or Kubernetes).

---

## Decisions to Confirm Before Phase 2

- **Frontend build tool & language:** Vite with JavaScript vs. TypeScript.
- **Backend build tool:** Maven vs. Gradle.
- **Authentication mechanism:** Stateless JWT via Spring Security vs. session-based auth.
- **Shared file access:** Passing PDF file paths on local disk vs. uploading PDF streams over HTTP between `backend/` and `ai-service/`.
