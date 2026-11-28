# RAG Project – Intelligent Document Retrieval and Question Answering

An end-to-end **Retrieval-Augmented Generation (RAG)** project that retrieves relevant information from documents and uses a Large Language Model (LLM) to generate context-aware answers.

The project explores different RAG techniques, including semantic search, hybrid search, reranking, metadata filtering, and agentic retrieval workflows.

## Overview

Traditional LLMs can generate incorrect or outdated information when they do not have access to the required knowledge.

This project addresses that limitation by combining document retrieval with LLM-based answer generation.

Instead of relying only on the model's internal knowledge, the system:

1. Retrieves relevant information from a document collection.
2. Identifies the most useful text chunks.
3. Uses the retrieved context to generate answers.
4. Provides responses grounded in the available information.

## Key Features

- **Semantic Search:** Retrieves relevant document chunks based on meaning.
- **Hybrid Search:** Combines keyword-based and semantic retrieval.
- **Reranking:** Uses a Cross-Encoder model to improve the ranking of retrieved results.
- **Metadata Filtering:** Filters documents using metadata such as year and other attributes.
- **Agentic RAG:** Demonstrates a multi-step retrieval and answer-generation workflow.
- **Vector Database:** Uses Actian VectorAI for storing and searching vector embeddings.
- **Local Embeddings:** Uses Sentence Transformers for generating text embeddings.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Actian VectorAI | Vector database |
| Docker | Running the vector database |
| Sentence Transformers | Text embeddings |
| Cross-Encoder | Reranking retrieved documents |
| Ollama / LLM provider | LLM integration, depending on configuration |
| UV | Python package and environment management |
| Git & GitHub | Version control |

## Project Structure

```text
rag_crash_course/
│
├── data/                       # Input documents and datasets
├── src/                        # Source code
├── local_data/                 # Local database data (not uploaded)
│
├── build_index.py              # Document indexing
├── commons.py                  # Common RAG functions
│
├── step1_basic_rag.py          # Basic RAG pipeline
├── step2_hybrid_search.py      # Hybrid retrieval
├── step3a_query_rewriting.py   # Query rewriting
├── step3b_reranking.py         # Cross-Encoder reranking
├── step4_metadata_filters.py   # Metadata-based filtering
├── step5_agentic_rag.py        # Agentic RAG workflow
│
├── docker-compose.yml          # Vector database configuration
├── pyproject.toml              # Project dependencies
├── uv.lock                     # Dependency lock file
├── .env                        # Environment configuration (private)
├── .gitignore                  # Git exclusions
└── README.md
```

## Architecture

```text
             User Question
                   |
                   v
            Query Processing
                   |
                   v
          Retrieval Techniques
                   |
          +--------+--------+
          |                 |
          v                 v
      Semantic Search   Keyword Search
          |                 |
          +--------+--------+
                   |
                   v
             Reranking
                   |
                   v
          Metadata Filtering
                   |
                   v
          Relevant Documents
                   |
                   v
             LLM Processing
                   |
                   v
             Final Answer
```

*The architecture illustrates the retrieval concepts explored in this project. Individual pipeline stages may use different retrieval strategies.*

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Akhil9336/Rag_Project.git
cd Rag_Project
```

### 2. Install UV

If UV is not installed:

```bash
pip install uv
```

### 3. Install Dependencies

```bash
uv sync
```

### 4. Configure Environment Variables

Create a `.env` file in the project root.

Configure the variables according to your selected LLM provider:

```env
VECTORAI_URL=localhost:6574
LLM_PROVIDER=your_provider
LLM_MODEL=your_model
```

Add the relevant API credentials if your selected provider requires them. Keep this file private.

### 5. Start Actian VectorAI

Make sure Docker Desktop is running, then execute:

```bash
docker compose up -d
```

Check the running container:

```bash
docker ps
```

### 6. Build the Document Index

```bash
uv run build_index.py
```

### 7. Run the RAG Pipelines

Run the individual stages:

```bash
uv run step1_basic_rag.py
```

```bash
uv run step2_hybrid_search.py
```

```bash
uv run step3a_query_rewriting.py
```

```bash
uv run step3b_reranking.py
```

```bash
uv run step4_metadata_filters.py
```

```bash
uv run step5_agentic_rag.py
```

*Run the scripts individually after completing their required setup and dependencies.*

## Example Use Cases

The project demonstrates retrieval and question answering using different types of information, including:

- Product and spare-parts catalogs.
- Company policies and employee leave information.
- Technical troubleshooting and maintenance instructions.
- Structured information retrieved using metadata filters.

### Example Query

**Question:**

How much does the oil filter for the Trail 250 cost?

**Retrieved Context:**

Spare Parts Catalog – Engine – Part ENG-0415: Oil filter for the Trail 250. Price: 14 euros.

**Expected Answer:**

The oil filter for the Trail 250 costs 14 euros.

## Learning Outcomes

Through this project, I am exploring and implementing:

- Retrieval-Augmented Generation fundamentals.
- Vector embeddings and semantic similarity.
- Vector database integration.
- Hybrid information retrieval.
- Cross-Encoder reranking.
- Metadata-based document retrieval.
- Query rewriting.
- Agentic RAG workflows.
- Context-grounded LLM responses.

## Future Improvements

- Integrate additional local LLMs.
- Improve document parsing and chunking.
- Add support for multiple document formats.
- Implement advanced conversational memory.
- Improve retrieval accuracy and evaluation.
- Develop a user-friendly web interface.
- Add document-level access control and security.

## Author

**Akhilesh Singh Yadav**

GitHub: [Akhil9336](https://github.com/Akhil9336)

Project Repository: [Rag_Project](https://github.com/Akhil9336/Rag_Project)

---

⭐ If you find this project useful, consider giving the repository a star.

