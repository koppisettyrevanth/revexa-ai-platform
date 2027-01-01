# REVEXA AI

An original, responsive AI workspace for chat, research, writing, and documents. This repository currently contains a static browser MVP; AI, search, accounts, and billing are clearly separated as integrations to configure rather than simulated as live services.

## Run the MVP

Serve the repository root with any static HTTP server. For example:

```powershell
python -m http.server 8000
```

Then open `http://localhost:8000`. The app needs no build step or package installation.

## What works now

- Responsive workspace navigation for chat, research, writing, and documents.
- Local demo replies for chat and writing; research explains that live search and citations are not connected.
- PDF text extraction (PDF.js is loaded from cdnjs when a PDF is selected) and local TXT, Markdown, and CSV reading. Extracted document text stays in browser memory and is limited to 50,000 characters; files are limited to 5 MB.
- Local conversation history, display name, and plan preview using this browser's `localStorage`. Uploaded file contents are not saved there.
- Free, Plus (₹299/month), and Pro (₹699/month) plan previews. Selecting a plan does not charge the user.
- Optional chat API integration: send `POST /api/chat` with `{ "question": "...", "mode": "chat|research|write|documents", "documentText": "..." }`; return JSON with a non-empty `"answer"` string. The API should authenticate, authorize, rate-limit, and protect any document context server-side. If no JSON response is available, the UI clearly labels its local preview.

## Before a public launch

- **Live AI and web search:** implement a trusted backend endpoint, choose and configure model/search providers, keep credentials server-side, and add privacy, safety, rate-limit, and cost controls. Research mode is not a live search engine today.
- **Secure accounts:** connect an authentication provider and backend for account registration, sessions, recovery, authorization, and data retention. The current profile is only a local display-name preview.
- **Subscriptions:** connect a billing provider that supports the intended Indian payment methods, taxes, recurring billing, cancellations, and customer support. Current plan selection is non-billable UI only.
- **PDF support:** PDF.js is fetched from cdnjs on the first PDF upload, so PDF extraction requires an internet connection and that CDN. Plain-text formats can be read without it.
- **Deployment and legal readiness:** choose hosting, configure HTTPS and security headers, domain and production monitoring, and prepare privacy/terms, AI and search disclosures, data-retention practices, and applicable Indian compliance requirements before collecting real user data or payments.

## Repository

- `index.html` — complete static MVP.
- `frontend/README.md` — current frontend behavior and integration contract.
- `backend/README.md` — backend responsibilities and launch prerequisites.
- `tests/README.md` — validation status and planned test coverage.
