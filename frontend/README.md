# REVEXA AI frontend

The frontend is a dependency-free static site: `index.html` is the public product website and `app.html` is the interactive workspace. Serve the repository root over HTTP to try both; see the root README for a quick-start command.

## Current behavior

- Chat, research, writing, and document workspaces share one responsive interface.
- Chat and writing show clearly labeled local demo replies. Research does not fabricate sources: live web search and citations are not configured.
- The document workspace reads TXT, Markdown, CSV, and PDF files locally in the browser. PDF reading loads the pinned PDF.js 3.11.174 build from cdnjs; PDF.js receives the document bytes only in the browser. Extracted text stays in memory and is capped at 50,000 characters. When a question is submitted with the local AI backend configured, that text is sent to the configured AI provider. Do not upload sensitive documents in this preview.
- Conversation history and preview preferences are stored in browser `localStorage`; uploaded files and extracted document text are not persisted.
- The account and subscription controls are previews, not authentication or billing.

## Local API and optional AI endpoint

Run `python backend/server.py` from the repository root to serve the frontend and local API on `http://127.0.0.1:8000`. The endpoint accepts:

```json
{
  "question": "The user's prompt",
  "mode": "chat",
  "documentText": "Extracted text, up to 50000 characters"
}
```

`mode` is one of `chat`, `research`, `write`, or `documents`. A successful JSON response includes a non-empty string `answer`. With no provider configured, the local backend returns `503` with `code: "ai_not_configured"` and the UI falls back to its labeled preview. Other backend errors are surfaced as failed requests instead of being presented as demo answers.

The local Python backend can proxy chat, writing, and extracted document context to an OpenAI-compatible provider. It exposes only configured model IDs to the workspace selector, and validates the selected ID on each request. Configure the provider's API key, default model, optional model allowlist, and base URL with server-side environment variables; never put provider credentials in frontend code. Research intentionally fails closed until a web-search provider is configured. See `backend/README.md` for the setup and security boundary.
