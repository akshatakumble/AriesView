# AriesView

> **Proprietary codebase — this repo documents architecture and contributions only.**

AriesView is a real estate investment and property management platform that combines traditional property management with AI-powered document intelligence — OCR lease extraction, RAG Q&A, legal clause detection, and a Neo4j knowledge graph.

Built during a software engineering internship.

---

## What it does

- **Legal Document Processing** — extracts structured fields (rent, term, clauses, parties) from commercial lease PDFs using OCR + GPT-4.1
- **RAG Q&A** — lets property managers query their documents in natural language; answers grounded in retrieved document chunks via Weaviate
- **Knowledge Graph** — Neo4j graph of properties, units, tenants, leases, and their relationships; enables multi-hop queries across the portfolio
- **Financial Analysis** — deal analyzer, financial dashboards, and property metrics
- **Property & Tenant Management** — multi-tenant SaaS with role-based access, Firebase authentication, and Azure Blob document storage

---

## Architecture

```mermaid
flowchart TD
    FE["Frontend\nNext.js 15 · React 18 · TypeScript\nTailwindCSS · Radix UI · Firebase Auth"]
    BE["Backend API\nNode.js · Express · PostgreSQL\nRedis/Valkey · Azure Blob Storage"]

    FE -->|REST| BE

    BE --> LEGAL["Legal AI Service\nFastAPI · GPT-4.1 · Ollama llama3.1\nField extraction from lease docs"]
    BE --> RAG["RAG Pipeline\nFastAPI · Weaviate\nDocument Q&A"]
    BE --> OCR["OCR Service\nFastAPI · Docling\nScanned PDF processing"]
    BE --> FIN["Financial Service\nFlask · PostgreSQL\nDeal analysis & metrics"]

    LEGAL --> AzureOAI["Azure OpenAI\nGPT-4.1"]
    RAG --> Weaviate["Weaviate\nVector DB"]
    RAG --> Neo4j["Neo4j\nKnowledge Graph"]
    OCR --> AzureBlob["Azure Blob Storage"]
```

---

## My Contributions

All four AI microservices were designed and built during the internship:

### OCR Service (`ocr-develop`)
- Built a FastAPI service to process scanned and digital lease PDFs
- Integrated **Docling** for OCR on scanned documents; direct text extraction for digital PDFs
- Output: clean structured text passed downstream to the Legal AI and RAG services

### RAG Pipeline (`rag-pipeline-develop`)
- Designed and implemented the full retrieval-augmented generation pipeline
- Chunked and embedded documents into **Weaviate** vector store
- Built query + retrieval + answer generation flow using **Azure OpenAI (GPT-4.1)**
- Integrated Neo4j graph traversal to enrich RAG answers with relationship context

### Neo4j Knowledge Graph (`neo4j-rag-main`)
- Designed the graph schema: nodes for `Property`, `Unit`, `Tenant`, `Lease`, `Clause`, `Party`
- Built ingestion pipeline to populate the graph from structured lease extractions
- Wrote Cypher queries enabling multi-hop portfolio-level questions (e.g. "which tenants have leases expiring in 90 days across all properties?")

### Legal AI Prediction Service (`legal-ai-prediction-main`)
- Built a FastAPI service that extracts 20+ structured legal fields from lease documents
- Primary extraction via **GPT-4.1** with structured output; fallback predictions via **Ollama (llama3.1:8b)** for cost efficiency
- Fields include: base rent, escalation clauses, term dates, permitted use, CAM charges, renewal options

---

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | Next.js 15, React 18, TypeScript, TailwindCSS, Radix UI, Firebase Auth |
| Backend | Node.js, Express, PostgreSQL, Redis/Valkey, Azure Blob Storage |
| AI Services | FastAPI, Flask, Azure OpenAI (GPT-4.1), Ollama (llama3.1:8b) |
| Vector DB | Weaviate |
| Knowledge Graph | Neo4j |
| OCR | Docling |
| Infrastructure | Docker, Docker Compose, Azure App Service, GitLab CI/CD |
