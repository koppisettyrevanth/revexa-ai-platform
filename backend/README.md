# Revexa AI local backend

`server.py` uses only the Python standard library. It serves the public website at `/`, the workspace at `/app.html`, and the same-origin `POST /api/chat` endpoint. By default it binds to `127.0.0.1:8000`.

Run from the repository root:

```powershell
python backend/server.py
```

Without AI configuration, chat, writing, and document requests return `503` with `code: "ai_not_configured"`; the browser then shows its clearly labeled local demo response. With configuration, the server sends prompts to an OpenAI-compatible chat-completions API:

```powershell
$env:REVEXA_AI_API_KEY = "your-provider-key"
$env:REVEXA_AI_MODEL = "your-default-model-id"
# Optional allowlist of additional models shown in the workspace selector
$env:REVEXA_AI_MODELS = "another-model-id,third-model-id"
# Optional; defaults to https://api.openai.com/v1
$env:REVEXA_AI_BASE_URL = "https://your-provider.example/v1"
python backend/server.py
```

The key is read only by the backend and is never returned by `/api/health` or sent to the browser. `/api/health` returns the configured model IDs so the workspace can offer only server-approved options; chat requests reject any model not in that allowlist. The backend accepts only HTTPS provider URLs, except HTTP URLs on loopback for local tests. It bounds request size, prompt length, document context, and provider timeout. Document text is treated as untrusted reference material in the model prompt.

Research requests fail closed with `search_not_configured`; this server does not search the web or invent citations. Choose and configure a search provider and implement source retrieval/citation handling before enabling live research.

## Important security boundary

This is a local development preview, **not a production backend**. It has no user authentication, authorization, persistent database, per-user quota, abuse prevention, or billing integration. It binds to loopback and refuses a non-loopback `REVEXA_HOST`; do not expose it to a network or deploy it publicly. Before public deployment, add an authentication/session provider, ownership checks, rate and cost limits, provider safety controls, production-grade server settings, HTTPS, observability, and privacy/data-retention controls.
