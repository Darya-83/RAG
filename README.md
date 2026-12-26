# Persian Hybrid RAG with Cross-Encoder Reranking

A Persian-language Retrieval-Augmented Generation (RAG) system that combines **BM25, dense vector search, Reciprocal Rank Fusion (RRF), and Cross-Encoder reranking** to improve document retrieval and generate context-grounded answers using Large Language Models (LLMs).

## Overview

This project implements a Hybrid RAG pipeline over a Persian-language document collection based on the book *Roshd* by Dr. Safaei.

The system combines keyword-based retrieval (BM25) and semantic search (FAISS). Their results are merged using Reciprocal Rank Fusion (RRF), then refined using a Cross-Encoder reranker. The most relevant passages are finally provided to an LLM to generate answers grounded in the retrieved documents.

## Data Availability

The original Persian document collection, evaluation questions, reference answers, and generated results are **not included in this repository** due to data-sharing and confidentiality restrictions.

Generated BM25 and FAISS indexes are also excluded.

The notebooks demonstrate the implementation and workflow. Reproducing the complete pipeline requires access to the original resources or an alternative compatible Persian document collection and evaluation dataset.

## Architecture

The pipeline consists of five main stages:

**1. Document Processing**
- Extract Persian text from DOCX documents using `python-docx`.
- Normalize and tokenize Persian text using shekar.
- Split documents into chunks of 200 tokens with 40-token overlap.
- Store processed chunks using Pandas and Parquet.

**2. Hybrid Retrieval**

- **BM25:** Sparse, keyword-based retrieval implemented using `bm25s`.
- **FAISS:** Dense semantic retrieval using `intfloat/multilingual-e5-base` embeddings and `IndexFlatIP` similarity search.

**3. Reciprocal Rank Fusion (RRF)**

Combine BM25 and dense retrieval rankings using RRF to produce a unified ranking without directly comparing their different relevance scores.

**4. Cross-Encoder Reranking**

Use `BAAI/bge-reranker-v2-m3` to evaluate query-document pairs and reorder retrieved passages according to their relevance.

**5. Answer Generation**

Generate context-grounded answers using either:
- **Qwen2.5-7B-Instruct:** Locally deployed with 4-bit quantization using BitsAndBytes.
- **GPT-4o-mini:** Accessed through an API.

The generation prompt instructs the LLM to rely on the retrieved context and avoid unsupported information.

## Technology Stack

| Component | Technology |
|---|---|
| Language | Python |
| Persian NLP | shekar |
| Data Processing | Pandas, NumPy |
| Sparse Retrieval | BM25s |
| Embeddings | multilingual-e5-base |
| Vector Search | FAISS |
| Rank Fusion | Reciprocal Rank Fusion |
| Reranking | BGE-Reranker-v2-m3 |
| Local LLM | Qwen2.5-7B-Instruct |
| API-based LLM | GPT-4o-mini |
| Deep Learning | PyTorch, Transformers |

## Key Features

- Persian-language document processing and normalization.
- Hybrid sparse and dense information retrieval.
- Semantic vector search using FAISS.
- Reciprocal Rank Fusion for combining retrieval results.
- Cross-Encoder reranking for improved retrieval relevance.
- Support for local and API-based LLM generation.
- Context-grounded Persian question answering.


## Future Improvements

- Quantitative retrieval evaluation using Recall@K, Precision@K, MRR, and nDCG@K.
- Comparative evaluation of BM25, dense retrieval, hybrid retrieval, and reranking.
- Automated evaluation of generated answers.
- Refactoring the notebooks into modular Python components.

## Author

Developed as a Persian-language information retrieval and Retrieval-Augmented Generation project.