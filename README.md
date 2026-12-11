# AI Knowledge Assistant

A full-stack .NET app where users upload documents, ask questions in a chat interface, and get answers grounded in those documents, with sources cited. Answers stream in live over SignalR, and document processing status is pushed to the client in real time.

The AI runs fully locally and free using [Ollama](https://ollama.com), with no cloud account or API key needed. Because the AI layer is built on `Microsoft.Extensions.AI` abstractions, it can be pointed at Azure OpenAI, OpenAI, or any OpenAI-compatible endpoint by changing configuration.

## Screenshots

**Upload with live processing status** (pushed over SignalR)

![Upload with live status](docs/screenshots/upload-status.png)

**Grounded chat answer from an uploaded document**

![Chat: What is Gen AI](docs/screenshots/chat-what-is-gen-ai.png)

**Streaming answers with a conversation history**

![Chat: types of Generative AI](docs/screenshots/chat-types-of-gen-ai-1.png)

![Chat: types of Generative AI, continued](docs/screenshots/chat-types-of-gen-ai-2.png)

**Behind the scenes:** the API log while a document is processed, showing chunks and their embeddings being saved with EF Core

![API log during document processing](docs/screenshots/terminal-log.png)
## Features

- **Authentication**: ASP.NET Core Identity with roles (Admin / User) and JWT bearer tokens
- **Document upload**: PDF, DOCX, and TXT files, with text extraction and chunking
- **Async processing**: uploads return immediately; a background worker extracts, chunks, and embeds each document
- **Live status**: SignalR pushes processing progress (Queued, Extracting, Chunking, Embedding, Completed or Failed) in real time
- **RAG pipeline**: each chunk is embedded locally, the question is embedded at query time, and the top chunks are retrieved by cosine similarity and sent to the model as context
- **Streaming chat**: answer tokens stream to the browser over a SignalR hub, with source citations
- **Blazor Server UI**: login, upload, and chat pages

## Architecture

Blazor Server UI (login / upload / chat)
        | HTTP + SignalR (JWT)
ASP.NET Core Web API
  |- Controllers: Auth, Documents, Chat
  |- Hubs: ProcessingHub (status), ChatHub (streaming answers)
  |- Background worker (Channel<Guid> queue)
        |
  +-----+------------------------------+
  | |
EF Core + SQL Server Ollama (local)
Users, roles, documents, - llama3.2: chat completion
chunks + embeddings - nomic-embed-text: embeddings


**Projects**

| Project | Purpose |
|---|---|
| `AIKnowledgeAssistant.Core` | Entities, enums, interfaces (no external dependencies) |
| `AIKnowledgeAssistant.Infrastructure` | EF Core DbContext, text extraction, chunking, RAG service |
| `AIKnowledgeAssistant.Api` | Web API, SignalR hubs, auth, background worker |
| `AIKnowledgeAssistant.Web` | Blazor Server front end |

## How the RAG flow works

1. A user uploads a file and the API returns `202 Accepted` immediately.
2. The background worker extracts the text, splits it into overlapping chunks, and generates an embedding for each chunk with Ollama. Chunks and embeddings are stored in SQL Server, and status updates are pushed over SignalR.
3. When the user asks a question, it is embedded and compared against all stored chunks using cosine similarity. The top 5 chunks become the context for the model.
4. The model is instructed to answer only from that context, and the answer streams back token by token with citations.

## Running locally

**Prerequisites**
- .NET 9 SDK
- SQL Server LocalDB (included with Visual Studio) or another SQL Server instance
- [Ollama](https://ollama.com/download)

**Setup**

git clone https://github.com/Shivamani1913/AI-Knowledge-Assistent.git
cd AI-Knowledge-Assistent

ollama pull llama3.2
ollama pull nomic-embed-text

dotnet ef database update --project AIKnowledgeAssistant.Infrastructure --startup-project AIKnowledgeAssistant.Api


**Run** (two terminals)

dotnet run --project AIKnowledgeAssistant.Api # http://localhost:5184 (Swagger at /swagger)
dotnet run --project AIKnowledgeAssistant.Web # http://localhost:5063


Open `http://localhost:5063/login`. If you have no account yet, register one through Swagger at `POST /api/Auth/register`, then log in, upload a document, and open the Chat page.

> Responses can take a while on CPU-only machines, since the model runs locally.

## Tech stack

ASP.NET Core 9, Blazor Server, SignalR, EF Core 9, SQL Server, ASP.NET Core Identity, JWT, Microsoft.Extensions.AI, Ollama (llama3.2, nomic-embed-text), PdfPig, OpenXML SDK

## Known limitations and next steps

- Retrieval is not yet filtered per user, so all uploaded documents are searchable by any logged-in user
- Vector search is brute-force cosine similarity in memory, which is fine for demo-scale data but would move to a vector index (for example Azure AI Search or pgvector) for production
- The processing queue is in-memory, so queued items are lost on restart
- The JWT is stored in browser `localStorage`
- Planned: admin analytics dashboard, admin-only processing hub, document deletion, public deployment

