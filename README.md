# REVEXA AI

An original, responsive AI workspace for chat, research, writing, and documents. This repository currently contains a static browser MVP; AI, search, accounts, and billing are clearly separated as integrations to configure rather than simulated as live services.

## Run the MVP

Run the local backend and static server with Python 3.10+ and its standard library:

```powershell
python backend/server.py
```

Then open `http://127.0.0.1:8000` for the public website or `http://127.0.0.1:8000/app.html` for the workspace. The project needs no build step or package installation. Alternatively, serve the repo root with a static server to try the browser-only demo (without the API).

## What works now

- Responsive public website and workspace navigation for chat, research, writing, and documents.
- Conversation-focused dashboard with saved chat history, an assistant-mode selector, an optional configured-model selector, and a touch-friendly composer with document attachment and research mode.
- Local demo replies for chat and writing; research explains that live search and citations are not connected.
- PDF text extraction (PDF.js is loaded from cdnjs when a PDF is selected) and local TXT, Markdown, and CSV reading. Extracted text stays in browser memory until a question is submitted to a configured AI provider; context is limited to 50,000 characters and files to 5 MB. Do not upload sensitive documents in this preview.
- Local conversation history, display name, and plan preview using this browser's `localStorage`. Uploaded file contents are not saved there.
- Free, Plus (₹299/month), and Pro (₹699/month) plan previews. Selecting a plan does not charge the user.
- Local Python API for chat, writing, and extracted document context, with server-side proxying to an optional OpenAI-compatible provider. Configure `REVEXA_AI_API_KEY` and `REVEXA_AI_MODEL`; optionally set `REVEXA_AI_MODELS` and `REVEXA_AI_BASE_URL`. The dashboard exposes only server-allowlisted models; credentials are not sent to the browser. Without AI configuration, the UI explicitly uses local demo replies.
- Backend request limits, configuration validation, loopback-only server binding, provider error handling, and safe treatment of document text as untrusted reference content.
- Research API requests fail closed until a search provider is configured; the app does not fabricate current facts or web citations.

## Before a public launch

- **AI provider:** select a provider/model and configure server-side credentials. The local adapter supports OpenAI-compatible chat-completions endpoints; verify the selected provider's compatibility, terms, privacy, and cost.
- **Live web search:** choose and configure a search provider and implement source retrieval/citation handling. Research mode intentionally fails closed today.
- **Production backend:** the included backend is only a loopback development preview. Add authentication, authorization, per-user rate and cost limits, durable storage policy, and production hosting/security before exposing it to a network.
- **Secure accounts:** connect an authentication provider and backend for account registration, sessions, recovery, authorization, and data retention. The current profile is only a local display-name preview.
- **Subscriptions:** connect a billing provider that supports the intended Indian payment methods, taxes, recurring billing, cancellations, and customer support. Current plan selection is non-billable UI only.
- **PDF support:** PDF.js is fetched from cdnjs on the first PDF upload, so PDF extraction requires an internet connection and that CDN. Plain-text formats can be read without it.
- **Deployment and legal readiness:** choose hosting, configure HTTPS and security headers, domain and production monitoring, and prepare privacy/terms, AI and search disclosures, data-retention practices, and applicable Indian compliance requirements before collecting real user data or payments.

## Repository

- `index.html` — public website with original branding, product overview, INR plan previews, and FAQ.
- `app.html` — responsive AI workspace.
- `backend/server.py` — loopback-only local static/API server.
- `frontend/README.md` — current frontend behavior and integration contract.
- `backend/README.md` — backend responsibilities and launch prerequisites.
- `tests/README.md` — validation status and planned test coverage.
