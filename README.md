# ResAI Backend

API and voice agent for ResAI, a study companion you talk to. Students upload
their notes, start a call and ask questions out loud. The assistant answers by
voice, looks things up in the uploaded documents or on the web, and can draw a
picture while it explains.

> **Hackathon project.** Built in February 2026 for a hackathon and left mostly
> as it was at the deadline. Read the [security note](#before-you-deploy)
> before putting it on a server.

The web app is in [hackathon-frontend](https://github.com/fraudenwp/hackathon-frontend).
The assistant speaks Turkish.

## What it does

- **Voice calls** over LiveKit. The user can interrupt the assistant mid-sentence.
- **Document search.** PDF, DOCX and TXT files are split, embedded and stored in
  ChromaDB, separately for each user.
- **Tools** the assistant can use during a call: document search, web search,
  news, Wikipedia and image generation.
- **Custom agents.** Give an agent a name and a topic, and a background task
  writes its system prompt. Each agent can have its own documents.
- **History.** Conversations are saved and summarised, with basic usage statistics.

## Voice pipeline

| Step | Used |
|---|---|
| Speech detection | Silero VAD |
| Speech to text | Freya STT on fal.ai |
| Language model | GPT-4o mini through fal.ai |
| Text to speech | Freya TTS on fal.ai |
| Images | GPT Image 1.5 on fal.ai |

Freya STT has no streaming endpoint, so `src/services/plugins/fal_stt.py` sends
the audio in short pieces while the user is still speaking. This gives partial
transcripts and a faster reply.

## Stack

FastAPI, LiveKit Agents, PostgreSQL 17, SQLModel, Alembic, Taskiq on Valkey,
ChromaDB, Cloudflare R2, Docker.

## Running locally

You need Docker, a [fal.ai](https://fal.ai) key and an R2 bucket.

1. Copy the environment file and fill in `FAL_API_KEY` and the `R2_*` values:

   ```bash
   cp .env.example .env
   ```

   The example file is written for production. For the dev stack, change these:

   ```
   BASE_URL=http://localhost:8004
   DATABASE_URL=postgresql+asyncpg://postgres:postgres@db:5432/resai
   VALKEY_WORKER_URL=redis://valkey-worker:6379
   LIVEKIT_URL=http://livekit:7880
   LIVEKIT_WS_URL=ws://localhost:7880
   LIVEKIT_API_KEY=devkey
   LIVEKIT_API_SECRET=secret
   ```

2. Create `livekit-config.yaml` next to the compose file. It is not in the repository:

   ```yaml
   port: 7880
   rtc:
     tcp_port: 7881
     port_range_start: 50000
     port_range_end: 50100
   ```

3. Start everything:

   ```bash
   docker compose -f docker-compose.dev.yml up --build -d
   ```

4. The web and worker containers wait for a debugger (ports 5678 and 6900) and do
   nothing until one attaches. `.vscode/launch.json` has the configurations.

5. Create the tables:

   ```bash
   docker compose -f docker-compose.dev.yml exec web alembic upgrade head
   ```

The API is on http://localhost:8004, its docs on http://localhost:8004/docs.

## Layout

```
src/
├── controller/          endpoints
├── crud/                database queries
├── models/              tables and request/response models
├── services/
│   ├── voice_agent.py   the call itself
│   ├── rag_service.py   embeddings and document search
│   ├── plugins/         speech to text and language model adapters for LiveKit
│   └── tools/           what the assistant can do during a call
├── tasks/               embedding, summaries, agent prompts
└── constants/           environment variables
migrations/              Alembic
```

## Before you deploy

- `SECRET_KEY`, `SECRET_KEY_ENCRYPTION` and `JWT_SECRET_KEY` fall back to values
  that are public in this repository. Always set your own.
- `docker-compose.yml` publishes the Valkey port without a password. Remove that
  port or block it in the firewall.

The rest is in [DEPLOYMENT.md](DEPLOYMENT.md).
