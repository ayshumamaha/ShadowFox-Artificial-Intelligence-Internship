# Production-Style Retrieval-Augmented Generation (RAG) Assistant

## Project Overview

The Production-Style Retrieval-Augmented Generation (RAG) Assistant is an advanced AI application designed to answer questions using information retrieved from uploaded documents.

The system supports multiple document formats, including PDF, TXT, and Markdown. It follows a multi-step retrieval workflow involving document ingestion, preprocessing, chunking, embedding generation, vector indexing, retrieval, and grounded answer generation.

The application is designed with a modular architecture and uses backend API development, data validation, retrieval orchestration, and containerization to demonstrate practical AI engineering concepts.

## Objectives

- Develop an advanced document-based RAG application.
- Support PDF, TXT, and Markdown documents.
- Implement document ingestion and preprocessing.
- Generate embeddings and maintain a vector index.
- Retrieve relevant document sections for user queries.
- Improve retrieval using query refinement and reranking.
- Generate context-grounded answers.
- Implement structured request and response validation.
- Develop a modular backend and user interface.
- Support reproducible deployment using Docker.

## Features

- **Multi-Format Document Ingestion:** Supports PDF, TXT, and Markdown files.
- **Document Processing:** Extracts and preprocesses document content.
- **Text Chunking:** Divides documents into manageable sections.
- **Embedding Generation:** Converts document chunks into vector representations.
- **Vector Indexing:** Uses FAISS for efficient similarity-based retrieval.
- **Document-Scoped Retrieval:** Retrieves information from the relevant uploaded documents.
- **Query Refinement:** Improves user queries where necessary.
- **Reranking:** Improves the relevance of retrieved document sections.
- **Grounded Answer Generation:** Generates answers using retrieved context.
- **Context Display:** Provides supporting document sections or citations.
- **Typed Validation:** Uses Pydantic for structured input and output validation.
- **Workflow Orchestration:** Uses LangGraph for managing multi-step AI workflows.
- **API Development:** Uses FastAPI to provide backend services.
- **User Interface:** Uses Streamlit for document uploads and question answering.
- **Containerization:** Uses Docker for reproducible application setup.

## Technologies Used

- Python
- FastAPI
- Streamlit
- Pydantic
- LangGraph
- FAISS
- Embedding Model
- LLM API
- Docker

## How It Works

1. The user uploads PDF, TXT, or Markdown documents.
2. The ingestion component extracts and preprocesses the content.
3. The documents are divided into smaller text chunks.
4. Embeddings are generated for each chunk.
5. The embeddings are stored in a FAISS vector index.
6. The user submits a question through the interface.
7. The query is refined where necessary.
8. Relevant document chunks are retrieved through vector search.
9. A reranking stage improves the relevance of the retrieved results.
10. The selected context is passed to the language model.
11. The system generates a grounded response.
12. The answer and supporting context are returned to the user.

## Project Structure

```text
Task3/
│
├── app.py
├── main.py
├── ingestion.py
├── retrieval.py
├── generation.py
├── models.py
├── requirements.txt
├── Dockerfile
├── .env
└── README.md
```

## Installation and Execution

1. Install Python and Docker on your system.
2. Install the required Python dependencies:

```bash
pip install -r requirements.txt
```

3. Configure the required LLM API key using an environment variable.
4. Start the FastAPI backend:

```bash
uvicorn main:app --reload
```

5. Start the Streamlit interface in another terminal:

```bash
streamlit run app.py
```

6. Alternatively, build and run the Docker container using the provided Dockerfile.

## Expected Outcome

A modular RAG-based AI assistant capable of processing multiple document formats, retrieving relevant information, improving retrieval quality, and generating answers grounded in uploaded documents.

## Conclusion

This project demonstrates advanced AI engineering concepts through the development of a production-style RAG workflow. It combines document processing, embeddings, vector retrieval, query refinement, reranking, grounded generation, API development, validation, and containerization into an integrated AI application.

## Author
M. Ayshwarya
