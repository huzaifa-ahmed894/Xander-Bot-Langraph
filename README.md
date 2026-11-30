# Xander Restaurant AI Assistant

A full-stack AI customer-support application for Xander Restaurant. The app uses
a FastAPI + LangGraph backend and a Next.js chat interface to answer menu
questions, handle complaints, report offers, preserve conversation history and
store complaint records.

## What it does

- Answers menu and price questions in Pakistani rupees
- Lists the current restaurant offer
- Collects a customer's name, phone, order ID and complaint
- Validates order IDs before saving complaints
- Keeps separate chat histories by session ID
- Reloads, restores and deletes conversation shortcuts in the frontend
- Uses SQLite for message and complaint persistence
- Includes an optional RAG module for restaurant knowledge documents

## Technology stack

| Area | Technology |
|---|---|
| Backend API | FastAPI, Pydantic |
| AI orchestration | LangGraph, LangGraph Supervisor |
| Model integration | LangChain OpenAI-compatible chat adapter |
| Primary provider | Groq |
| Alternative provider | Ollama |
| Persistence | SQLite |
| Optional vector store | ChromaDB |
| Frontend | Next.js 16 App Router, React 19, TypeScript |
| Styling | Tailwind CSS |
| Markdown | react-markdown, remark-gfm, highlight.js |

## High-level design

```mermaid
flowchart LR
    U[Customer] --> FE[Next.js Chat UI<br/>:3000]
    FE --> PX[Next.js API Proxy<br/>/api/ai/*]
    PX --> API[FastAPI<br/>:8000 /ai/*]

    API --> CHAT[Chat endpoint]
    API --> HISTORY[History endpoints]
    CHAT --> SERVICE[AI Agent Service]
    HISTORY --> SQLITE[SQLite Database]

    SERVICE --> SUP[LangGraph Supervisor]
    SUP --> MENU[Menu Agent]
    SUP --> COMPLAINT[Complaint Agent]
    SUP --> OFFER[Offer Agent]

    MENU --> FETCH[fetch_menu]
    COMPLAINT --> VALIDATE[validate_order_id]
    COMPLAINT --> LOG[log_complaint]
    OFFER --> DISCOUNT[get_discounts]

    SUP --> GROQ[Groq OpenAI-compatible API]
    SUP -. alternative .-> OLLAMA[Ollama localhost:11434]

    FETCH --> SERVICE
    VALIDATE --> SERVICE
    LOG --> SQLITE
    GROQ --> SUP
    OLLAMA --> SUP

    SERVICE --> SQLITE
```

### Request flow

```mermaid
sequenceDiagram
    actor User
    participant UI as Next.js UI
    participant Proxy as Next.js API proxy
    participant API as FastAPI
    participant Agent as LangGraph supervisor
    participant DB as SQLite

    User->>UI: Sends a question
    UI->>Proxy: POST /api/ai/chat
    Proxy->>API: POST /ai/chat
    API->>DB: Load session messages
    DB-->>API: Conversation history
    API->>Agent: Invoke with history and new question
    Agent-->>API: Final worker answer
    API->>DB: Save user and AI messages
    API-->>Proxy: session_id and answer
    Proxy-->>UI: Validated chat response
    UI-->>User: Render answer
```

The frontend does not call FastAPI directly. Next.js forwards requests from
same-origin routes, which keeps `BACKEND_URL` server-side and avoids a browser
CORS dependency.

## Low-level design

### Backend structure

| Path | Responsibility |
|---|---|
| `backend/main.py` | Creates the FastAPI application, initializes SQLite and registers routes |
| `backend/middlewares/authenticate.py` | API-key middleware implementation |
| `backend/modules/ai_agent/router.py` | Chat and history HTTP routes |
| `backend/modules/ai_agent/schema.py` | Pydantic chat request model |
| `backend/modules/ai_agent/service.py` | Loads history, runs the graph, extracts the final answer and saves messages |
| `backend/modules/ai_agent/supervisor.py` | Builds the supervisor and menu, complaint and offer agents |
| `backend/modules/ai_agent/graph.py` | Builds a LangGraph chat loop and configures Groq or Ollama |
| `backend/modules/ai_agent/tools.py` | Restaurant menu, order validation, complaint and discount tools |
| `backend/core/database/sqlite.py` | SQLite initialization and message/complaint operations |
| `backend/core/settings.py` | Project-relative paths and environment loading |
| `backend/modules/knowledge/service.py` | ChromaDB document indexing and knowledge retrieval |
| `backend/scripts/ingest.py` | CLI entry point for rebuilding the knowledge index |

### LangGraph supervisor flow

```mermaid
flowchart TD
    START[Incoming question] --> SUPERVISOR{Supervisor routes intent}
    SUPERVISOR -->|Menu or price| MENU[menu_agent]
    SUPERVISOR -->|Complaint| COMPLAINT[complaint_agent]
    SUPERVISOR -->|Offer or discount| OFFER[offer_agent]
    SUPERVISOR -->|Greeting| DIRECT[Supervisor replies directly]

    MENU --> MENU_TOOL[fetch_menu]
    MENU_TOOL --> MENU_RESULT[Return menu and PKR prices]
    MENU_RESULT --> END[Final response]

    COMPLAINT --> DETAILS{Required details collected?}
    DETAILS -->|Missing| ASK[Ask customer]
    DETAILS -->|Complete| VALIDATE[validate_order_id]
    VALIDATE -->|Invalid| ASK
    VALIDATE -->|Valid| SAVE[log_complaint]
    SAVE --> COMPLAINT_DB[(complaints table)]
    COMPLAINT_DB --> END

    OFFER --> DISCOUNT_TOOL[get_discounts]
    DISCOUNT_TOOL --> END
    DIRECT --> END
```

The supervisor is compiled with a recursion limit of 12 in the chat service.
This prevents an agent loop from continuing indefinitely.

### Agent tools

| Tool | Input | Behavior |
|---|---|---|
| `fetch_menu` | None | Returns Zinger Burger, Chicken Biryani and Club Sandwich with PKR prices |
| `validate_order_id` | `order_id` | Checks demo IDs: `OR-1045`, `OR-1046`, `OR-1047` |
| `log_complaint` | Name, order ID, phone, complaint | Validates persistence inputs and returns a complaint ID and status |
| `get_discounts` | None | Returns the configured restaurant offer |

Complaint rows use a unique logical tuple of customer name, order ID, phone and
complaint. Repeated identical requests therefore return the existing complaint
ID instead of creating a duplicate.

### SQLite data model

```mermaid
erDiagram
    MESSAGES {
        integer id PK
        text session_id
        text message_json
    }

    COMPLAINTS {
        integer id PK
        text customer_name
        text order_id
        text phone
        text complaint
        text status
    }
```

Messages are serialized LangChain message objects and stored in insertion order.
They are reconstructed with `session_id` for history and agent context. Complaint
status defaults to `Pending`.

### API

| Method | Route | Purpose |
|---|---|---|
| `GET` | `/` | Basic backend health/status response |
| `POST` | `/ai/chat` | Run the agent and return an answer |
| `GET` | `/ai/history?session_id=...` | Get one session's visible history |
| `GET` | `/ai/history` | Get all histories grouped by session |
| `DELETE` | `/ai/history/{session_id}` | Delete a session's stored messages |

Chat request:

```json
{
  "query": "What is on the menu?",
  "session_id": "6b8b8f7c-7a1c-4bd6-9e58-728ed1dd4ec1"
}
```

Chat response:

```json
{
  "session_id": "6b8b8f7c-7a1c-4bd6-9e58-728ed1dd4ec1",
  "answer": "Zinger Burger costs Rs. 850."
}
```

Visible history response:

```json
{
  "session_id": "6b8b8f7c-7a1c-4bd6-9e58-728ed1dd4ec1",
  "messages": [
    { "role": "user", "content": "What is on the menu?" },
    { "role": "ai", "content": "Zinger Burger costs Rs. 850." }
  ]
}
```

Tool calls and internal supervisor hand-off messages are filtered from history.

### Frontend structure

| Path | Responsibility |
|---|---|
| `frontend/src/app/page.tsx` | Main application page |
| `frontend/src/app/api/ai/chat/route.ts` | Validates and proxies chat requests |
| `frontend/src/app/api/ai/history/route.ts` | Validates and proxies history requests |
| `frontend/src/components/chat-app.tsx` | Conversation workspace |
| `frontend/src/components/sidebar.tsx` | Session navigation and controls |
| `frontend/src/components/composer.tsx` | Message composer and keyboard behavior |
| `frontend/src/components/message-list.tsx` | Conversation rendering |
| `frontend/src/components/markdown.tsx` | Safe Markdown rendering |
| `frontend/src/hooks/use-chat.ts` | Conversation and request state |
| `frontend/src/hooks/use-theme.ts` | Light/dark theme preference |
| `frontend/src/lib/api.ts` | Browser API client |
| `frontend/src/lib/backend.ts` | Server-side FastAPI forwarding |
| `frontend/src/lib/contracts.ts` | Response shape validation |
| `frontend/src/lib/storage.ts` | Browser conversation metadata |

The frontend stores conversation IDs and titles in `localStorage`; actual
messages are loaded from the backend. Conversation shortcuts are not a database
of chat ownership, and deleting a shortcut does not automatically delete server
history.

## Setup

### Requirements

- Python 3.11+
- [uv](https://docs.astral.sh/uv/)
- Node.js 22.17+
- A Groq API key, or a running Ollama server

### 1. Configure the backend

```bash
cd backend
uv sync
```

Copy the example environment file:

```bash
cp .env.example .env
```

Set the provider key and model:

```dotenv
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=openai/gpt-oss-120b

OLLAMA_MODEL=qwen3:4b
```

The chat service currently builds the supervisor with Groq. To use Ollama, change
the service initialization in `backend/modules/ai_agent/service.py` to
`build_supervisor("ollama")` and run Ollama on port `11434`.

Start FastAPI:

```bash
uv run fastapi dev
```

The backend runs at `http://localhost:8000`. API documentation is available at
`http://localhost:8000/docs`.

### 2. Configure the frontend

In a second terminal:

```bash
cd frontend
npm install
cp .env.example .env.local
npm run dev
```

`.env.local` defaults to:

```dotenv
BACKEND_URL=http://localhost:8000
```

Open `http://localhost:3000`.

### 3. Optional knowledge index

The knowledge module reads
`backend/knowledge/xander_restaurant_knowledge_base.txt` and stores document
chunks in ChromaDB under `backend/data/chroma`.

```bash
cd backend
uv run python -m scripts.ingest
```

The index module also references OpenRouter for embeddings and can require an
additional `OPENROUTER_API_KEY` configuration before use. The default supervisor
tools do not currently include a knowledge retrieval tool.

## Checks

Frontend:

```bash
cd frontend
npm run lint
npm run typecheck
npm run build
npm test
```

Backend:

```bash
cd backend
uv run python -m unittest tests/test_agent.py
```

## Project layout

```text
Enterprise_AI_Agent/
├── backend/
│   ├── core/
│   │   ├── database/
│   │   └── services/
│   ├── middlewares/
│   ├── modules/
│   │   ├── ai_agent/
│   │   └── knowledge/
│   ├── data/
│   ├── knowledge/
│   ├── scripts/
│   └── tests/
└── frontend/
    ├── src/
    │   ├── app/
    │   ├── components/
    │   ├── hooks/
    │   └── lib/
    └── tests/
```

## Security and operational notes

- The middleware and delete route exist, but API authentication is not currently
  enabled in `backend/main.py`.
- Session IDs act as conversation identifiers; there is no user ownership or
  authorization layer.
- The `.env`, `.env.local`, SQLite database and provider API keys must not be
  committed.
- The frontend has a 12,000-character message limit and a 200-character session
  ID limit.
- Next.js forwards provider failures as generic 502/503/504 responses and applies
  a three-minute request timeout.
- There is no automatic chat retry in the browser proxy; if a request times out,
  reload history to determine whether the turn was persisted.

## Known limitations

- Restaurant menu, discount and order ID data are currently demo/hardcoded data.
- The knowledge retrieval module is present, but it is not wired into the active
  supervisor agent tools.
- The frontend has no delete-session shortcut in the current proxy routes,
  although the backend exposes `DELETE /ai/history/{session_id}`.
- Backend tests and implementation have portions written for a different graph
  interface and should be reconciled before relying on the current test suite as
  a full regression suite.
