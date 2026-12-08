# Document-Based Question Answering Assistant

## Project Overview

The Document-Based Question Answering Assistant is an AI application that allows users to upload documents and ask questions based on their contents.

The application uses document processing, text extraction, chunking, embeddings, and vector similarity search to retrieve relevant information. The retrieved content is then provided to an AI model to generate answers grounded in the uploaded documents.

## Objectives

- Develop a document-based question-answering application.
- Support PDF and text document uploads.
- Extract and preprocess document content.
- Divide lengthy documents into smaller text chunks.
- Generate embeddings for document chunks.
- Implement vector search for relevant information retrieval.
- Generate answers based on retrieved document content.

## Features

- **Document Upload:** Supports PDF and text files.
- **Text Extraction:** Extracts readable content from uploaded documents.
- **Text Chunking:** Divides lengthy content into smaller sections.
- **Embedding Generation:** Converts text chunks into numerical representations.
- **Vector Search:** Retrieves relevant content using similarity-based search.
- **Question Answering:** Generates answers using retrieved document context.
- **Context Display:** Shows supporting document content.
- **Input Validation:** Handles invalid files and empty questions.

## Technologies Used

- Python
- Streamlit
- Sentence Transformers / Embedding Model
- FAISS
- PDF and Text Processing Libraries
- LLM API

## How It Works

1. The user uploads a PDF or text document.
2. The application extracts the document content.
3. The extracted text is divided into smaller chunks.
4. Embeddings are generated for the chunks.
5. The embeddings are stored in a vector index.
6. The user enters a question.
7. The application converts the question into an embedding.
8. Vector similarity search retrieves relevant document chunks.
9. The retrieved context is passed to the language model.
10. The generated answer and supporting context are displayed to the user.

## Project Structure

```text
Task2/
│
├── app.py
├── document_processor.py
├── requirements.txt
├── .env
└── README.md
```

## Installation and Execution

1. Install Python on your system.
2. Install the required dependencies:

```bash
pip install -r requirements.txt
```

3. Configure the required LLM API key using an environment variable.
4. Run the application:

```bash
streamlit run app.py
```

## Expected Outcome

A working document-based question-answering assistant that retrieves relevant information from uploaded PDF or text documents and generates answers based on the retrieved content.

## Conclusion

This project demonstrates the implementation of a retrieval-based AI workflow using document processing, text chunking, embeddings, vector search, and context-grounded answer generation.

## Author
M. Ayshwarya
