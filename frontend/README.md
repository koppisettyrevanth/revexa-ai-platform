# REVEXA AI frontend

The current frontend is a dependency-free static MVP in the repository-root `index.html`. Serve the repository root over HTTP to try it; see the root README for a quick-start command.

## Current behavior

- Chat, research, writing, and document workspaces share one responsive interface.
- Chat and writing show clearly labeled local demo replies. Research does not fabricate sources: live web search and citations are not configured.
- The document workspace reads TXT, Markdown, CSV, and PDF files locally in the browser. PDF reading loads the pinned PDF.js 3.11.174 build from cdnjs; PDF.js receives the document bytes only in the browser. Extracted text stays in memory and is capped at 50,000 characters.
- Conversation history and preview preferences are stored in browser `localStorage`; uploaded files and extracted document text are not persisted.
- The account and subscription controls are previews, not authentication or billing.

## Optional AI endpoint

When available at the same origin, `POST /api/chat` receives a JSON object:

```json
{
  "question": "The user's prompt",
  "mode": "chat",
  "documentText": "Extracted text, up to 50000 characters"
}
```

`mode` is one of `chat`, `research`, `write`, or `documents`. A successful JSON response must include a non-empty string `answer`. Do not place AI provider keys in frontend code. The backend must enforce authentication and authorization where applicable, input validation, document-size limits, rate limits, privacy controls, and safe provider usage.
