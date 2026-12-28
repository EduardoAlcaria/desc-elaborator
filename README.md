# desc-elaborator

Self-hosted local-LLM proxy. FastAPI backend talks to [Ollama](https://ollama.com) running locally, no cloud API keys, no per-token cost. Deployable via Docker Compose, optionally exposed to the internet via Cloudflare Tunnel.

Originally built to elaborate short text descriptions into fuller ones. The backend is now generic: caller sends any `system_prompt` + `user_prompt`, gets a completion back.

## Stack

- **Backend**: Python 3.11, FastAPI, Uvicorn, httpx
- **LLM**: Ollama (default model `qwen2.5:3b`), called over HTTP (`/api/generate`)
- **Exposure**: Cloudflare Tunnel (optional, `cloudflared`)
- **Frontend**: none currently. A static HTML/JS UI existed early on but was removed when the backend API was generalized (see [History](#history)). Any client (web, CLI, script) can call the API directly.

## Project structure

```
desc-elaborator/
├── backend/
│   ├── main.py            # FastAPI app — the whole backend
│   ├── requirements.txt
│   └── Dockerfile
├── docker-compose.yml      # ollama + backend + tunnel services
├── cloudflared-config.yml  # cloudflared ingress config (see caveat below)
└── .env                    # local secrets/config, gitignored — not committed
```

## Setup

1. Copy `.env.example` to `.env` and fill in values.
2. Have Ollama running with the model pulled:
   ```
   ollama pull qwen2.5:3b
   ```
3. Start the backend:
   ```
   docker compose up backend
   ```
   Backend listens on `localhost:8000`.

### Compose profiles

Plain `docker compose up` only starts `backend`. Two services are opt-in via profiles:

- `docker compose --profile docker-ollama up` — also runs Ollama in a container instead of on the host. Set `OLLAMA_URL=http://ollama:11434` (default) in that case.
- `docker compose --profile tunnel up` — also runs `cloudflared`, exposing the backend publicly. Requires `CLOUDFLARE_TUNNEL_TOKEN`.

If Ollama runs on the host instead of in Docker, set `OLLAMA_URL=http://host.docker.internal:11434`.

### Running the backend without Docker

```
cd backend
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8000
```

## Environment variables

| Variable | Default | Purpose |
|---|---|---|
| `OLLAMA_URL` | `http://ollama:11434` | Base URL of the Ollama server |
| `OLLAMA_MODEL` | `qwen2.5:3b` | Model name used for generation |
| `CLOUDFLARE_TUNNEL_TOKEN` | — | Only needed with the `tunnel` profile |

## API

### `POST /api/ai/complete`

```json
{
  "system_prompt": "You are an expert writer.",
  "user_prompt": "a red bike",
  "temperature": 0.3
}
```

→ `200 { "text": "<generated text>" }`
→ `400` if `user_prompt` is blank
→ `502` if Ollama call fails

### `GET /health`

→ `200 { "status": "ok" }`

CORS is wide open (`allow_origins=["*"]`) — fine for personal use, tighten before exposing to others.

## Known caveat: Cloudflare tunnel config

Two tunnel mechanisms exist and disagree:

- `docker-compose.yml`'s `tunnel` service runs `cloudflared` with a **token** (dashboard-managed tunnel), pointing wherever that tunnel's dashboard ingress is configured.
- `cloudflared-config.yml` is a separate **credentials-file**-based config (local, non-Docker `cloudflared tunnel run`) that routes `desc-elaborator.alcaria.dev` → `localhost:3030` — a leftover from the deleted nginx frontend. Backend now runs on `8000`, so this file is stale if still in use; update the port or retire the file.

Pick one tunnel strategy and drop the other.

## History

- Backend started as a purpose-built `/elaborate` endpoint (hardcoded "elaborate this description" prompt) paired with a static HTML frontend.
- Later generalized into `/api/ai/complete`, a generic completion proxy — the frontend was removed rather than updated to match. Old frontend recoverable from git history if needed (`git show ecda464:frontend/index.html`).
