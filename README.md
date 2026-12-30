# docmind
# DocMind

DocMind is an AI-powered document Q&A backend. Upload your documents, ask questions in natural language, and get answers with citations to the source content.

## Features

- **Document upload and indexing:** files are parsed, split into chunks and stored as embeddings in PGVector.
- **Retrieval-Augmented Generation (RAG):** answers are grounded in the relevant chunks of your documents.
- **Citations:** responses include references to the retrieved chunks.
- **Flexible search:** ask about a single document or across all your documents.
- **JWT authentication:** API endpoints are protected with Spring Security.
- **User-level isolation:** each user can access only their own documents and conversations.
- **Conversation memory:** chat history is stored in PostgreSQL for multi-turn conversations.

## Tech Stack

- Java, Spring Boot
- Spring AI with OpenAI
- PostgreSQL with PGVector
- Spring Security, JWT
- Spring Data JPA

## Architecture

```mermaid
graph TD
    User["Client"] -->|JWT| API["REST API"]
    API --> Upload["Document ingestion"]
    Upload --> Meta[("PostgreSQL: metadata")]
    Upload --> Vec[("PGVector: embeddings")]
    API --> Rag["RagService"]
    Rag -->|Filtered by userId| Vec
    Rag --> Memory[("PostgreSQL: chat history")]
    Rag --> LLM["OpenAI LLM"]
    LLM -->|Answer with citations| User
```

## Getting Started

### Prerequisites

- JDK 17 or later
- Maven
- Docker
- An OpenAI API key

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/docmind.git
cd docmind
```

### 2. Start PostgreSQL with PGVector

```bash
docker run -d --name docmind-db \
  -e POSTGRES_DB=docmind \
  -e POSTGRES_USER=docmind \
  -e POSTGRES_PASSWORD=docmind \
  -p 5432:5432 \
  pgvector/pgvector:pg17
```

The password above is for local development only.

### 3. Set environment variables

```bash
export SPRING_AI_OPENAI_API_KEY=<your-api-key>
export SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/docmind
export SPRING_DATASOURCE_USERNAME=docmind
export SPRING_DATASOURCE_PASSWORD=docmind
```

### 4. Run the application

```bash
mvn spring-boot:run
```

## API Overview

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/v1/auth/*` | Register and log in |
| `POST` | `/api/v1/documents/upload` | Upload and index a document |
| `POST` | `/api/v1/chat/query` | Ask a question |
| `GET` | `/api/v1/chat/conversations` | List your conversations |
| `GET` | `/api/v1/chat/conversations/{id}/messages` | Get messages in a conversation |
| `DELETE` | `/api/v1/chat/conversations/{id}` | Delete a conversation |

Send the token with protected requests: `Authorization: Bearer <token>`

### Example request

```json
POST /api/v1/chat/query
{
  "question": "What is the notice period?",
  "conversationId": null,
  "documentId": null
}
```

## Author

**Abhay Shukla**
