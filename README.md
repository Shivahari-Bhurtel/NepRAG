# NepRAG
<<<<<<< HEAD
A Nepali document intelligence system using Retrieval-Augmented Generation (RAG) to process PDFs, retrieve relevant information, and generate grounded answers with page-level citations. Built with Python, LangChain, BGE-M3, Qdrant, FastAPI, and Gemini.
=======

NepRAG is a Nepali document intelligence project under development. Its goal is to let users upload PDF documents, ask questions in Nepali or English, and receive answers grounded in those documents with page-level citations.

> **Status:** Early development. The application pipeline and user-facing features described below are planned; they are not yet implemented.

## Goals

- Support question answering over user-provided Nepali and English documents.
- Ground generated answers in retrieved document content and cite relevant pages.
- Build a retrieval pipeline that can combine semantic and lexical search.
- Provide a simple web interface for document upload and question answering.

## Planned architecture

1. A planned React and TypeScript frontend will handle PDF uploads and questions.
2. A planned FastAPI backend will coordinate document processing and question answering.
3. PyMuPDF will extract text and page information from PDFs.
4. LangChain will orchestrate document processing, retrieval, and generation.
5. Sentence Transformers will run BAAI BGE-M3 embeddings; a BGE reranker is also planned.
6. Qdrant will store and search document vectors. Dense, BM25, and hybrid retrieval are planned.
7. Google Gemini will generate answers grounded in retrieved passages, with page-level citations.

This describes the intended design, not a working application flow.

## Technology stack

| Area | Technology | Status |
| --- | --- | --- |
| Backend | FastAPI | Dependency installed; API not implemented |
| Frontend | React, TypeScript | Planned |
| PDF extraction | PyMuPDF | Dependency installed; pipeline not implemented |
| Orchestration | LangChain | Dependencies installed; pipeline not implemented |
| Embeddings | BAAI BGE-M3 via Sentence Transformers | Dependencies installed; model not downloaded or integrated |
| Vector database | Qdrant | Client dependencies installed; storage and retrieval not implemented |
| Retrieval | Dense, BM25, hybrid | Planned |
| Reranking | BGE reranker | Planned |
| LLM | Google Gemini | Integration dependency installed; generation flow not implemented |

## Development roadmap

1. Implement PDF ingestion with page-aware text extraction.
2. Add chunking and BGE-M3 embedding generation.
3. Store and retrieve chunks with Qdrant; add dense, BM25, and hybrid retrieval.
4. Add BGE reranking and Gemini answer generation with page-level citations.
5. Build the FastAPI endpoints and React/TypeScript interface.
6. Add tests, documentation, and evaluation for Nepali and English questions.

## Local development setup

The repository currently contains the Python dependency environment only; there is no application entry point or command to run NepRAG yet.

Prerequisites: macOS with Python 3.12 and pip. From the project root:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

The project dependencies are listed in [`requirements.txt`](requirements.txt). The BGE-M3 model weights are not included and have not been downloaded. Gemini API configuration and application startup instructions will be documented when those features are implemented.
>>>>>>> 6d99a71 (Initial NepRAG project setup)
