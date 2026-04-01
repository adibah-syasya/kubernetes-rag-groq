# kubernetes-rag-groq

A Retrieval-Augmented Generation (RAG) pipeline built from scratch for Kubernetes Q&A — no abstraction frameworks, just the raw components.

## What it does

Ask questions about Kubernetes and get answers grounded in the actual documentation. The pipeline scrapes the docs, chunks and embeds them, stores them in a vector database, and retrieves relevant context before querying an LLM.

## How it works

The project is split into 3 notebooks:

**Part 1 — Data Preparation**
Scrapes Kubernetes documentation using Selenium. Outputs raw text saved to `scraped.txt` and structured JSON files (`kubernetes_docs.json`, `service_networking_docs.json`).

**Part 2 — Embed & Chunk**
Chunks the scraped docs and embeds them using `all-MiniLM-L6-v2` (Sentence Transformers). Stores vectors in ChromaDB. Outputs `kubernetes_rag.jsonl`.

**Part 3 — RAG Pipeline**
Takes a user query → embeds it → retrieves top-k relevant chunks from ChromaDB → passes context + query to Groq's LLaMA 3.3 70B model → returns a grounded answer.

## Stack

- **Scraping** — Selenium
- **Embeddings** — Sentence Transformers (`all-MiniLM-L6-v2`)
- **Vector store** — ChromaDB
- **LLM** — Groq API (`llama-3.3-70b-versatile`)

## Setup

1. Clone the repo
```bash
   git clone https://github.com/adibah-syasya/kubernetes-rag-groq.git
   cd kubernetes-rag-groq
```

2. Install dependencies
```bash
   pip install selenium sentence-transformers chromadb groq
```

3. Add your Groq API key
```python
   GROQ_API_KEY = "your_key_here"
```

4. Run the notebooks in order: Part 1 → Part 2 → Part 3

## Notes

- Groq free tier works fine for this
- ChromaDB runs locally, no setup needed
- Built without LangChain or similar frameworks intentionally — to understand each layer of the RAG pipeline before abstracting it away
