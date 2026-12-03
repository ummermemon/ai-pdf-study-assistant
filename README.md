# AI PDF Study Assistant

An AI-powered PDF Study Assistant that helps students understand, explore, and learn from their PDF documents using **Retrieval-Augmented Generation (RAG)** and Large Language Models (LLMs).

## Overview

AI PDF Study Assistant allows users to upload PDF documents and interact with their content through natural language questions. Instead of manually searching through lengthy documents, users can ask questions and receive context-aware answers based on the uploaded study materials.

The project aims to make learning easier, faster, and more interactive using Generative AI.

## Key Features

- Upload and process PDF documents.
- Extract text from PDF files.
- Split extracted text into smaller chunks.
- Generate embeddings for document chunks.
- Store and retrieve relevant document information.
- Ask questions about uploaded PDFs.
- Generate context-aware answers using RAG.
- Provide accurate responses based on document content.

*Features will be implemented progressively during development.*

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| FastAPI | Backend API development |
| RAG | Retrieval-Augmented Generation |
| LLMs | Natural language understanding and answer generation |
| Embeddings | Semantic representation of text |
| Vector Database | Store and retrieve document embeddings |
| PostgreSQL | Relational database |
| Git & GitHub | Version control |

## Project Architecture

The application will follow this workflow:

1. User uploads a PDF document.
2. Text is extracted from the PDF.
3. Extracted text is divided into smaller chunks.
4. Embeddings are generated for each chunk.
5. Embeddings are stored in a vector database.
6. User asks a question.
7. Relevant chunks are retrieved using semantic search.
8. Retrieved context is passed to the LLM.
9. The LLM generates an answer based on the retrieved context.

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/ummermemon/ai-pdf-study-assistant.git
```

### 2. Navigate to the project directory

```bash
cd ai-pdf-study-assistant
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the virtual environment

**Windows:**

```bash
venv\Scripts\activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the application

```bash
uvicorn main:app --reload
```

Open the API documentation:

```text
http://127.0.0.1:8000/docs
```

## Project Status

<mark>🚧 Currently Under Development</mark>

This project is being developed step by step, starting with PDF processing and gradually implementing the complete RAG pipeline.

## Future Improvements

- Multi-PDF support.
- Chat history and conversation management.
- Source citations for generated answers.
- User authentication.
- Document management.
- Improved retrieval accuracy.
- Frontend integration.

## Author

**Ummer Memon**

- GitHub: https://github.com/ummermemon

---

If you find this project interesting, consider giving it a ⭐ on GitHub!