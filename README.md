# Cold Email AI

An early-stage full-stack scaffold for exploring AI-assisted professional email drafting. The intended workflow is to provide context about a recipient, generate a draft that reflects the sender's purpose, and keep the final review and decision with the user.

## Current state

The default `phase-1-ui` branch contains the initial project setup:

- **Frontend:** React, TypeScript and Vite with a starter UI.
- **Backend:** Python and FastAPI with a root health-check endpoint.
- **Dependencies:** initial libraries for HTTP requests, UI development and potential future language-model integration.

The drafting interface, LLM integration, recipient research, persistence and email sending are **not implemented** in the current branch. No provider credentials are needed to run the existing health endpoint.

## Run locally

### Backend

Requires Python and a virtual environment.

```bash
git clone https://github.com/DVerma19/cold-email-ai.git
cd cold-email-ai/backend
python -m venv .venv
```

Activate the environment (Windows: `.venv\Scripts\activate`; macOS/Linux: `source .venv/bin/activate`), then:

```bash
python -m pip install -r requirements.txt
python -m uvicorn main:app --reload
```

The service exposes:

| Route | Expected response |
| --- | --- |
| `GET /` | `{"status":"running"}` |
| `GET /docs` | Interactive FastAPI API documentation |

### Frontend

In a second terminal, from the repository root:

```bash
cd frontend
npm ci
npm run dev
```

Use a Node.js release supported by the installed Vite version (see [package.json](frontend/package.json)). Open the local URL printed by Vite.

```bash
npm run lint
npm run build
```

These commands check the frontend scaffold. The existing frontend does not yet call the backend.

## Project structure

| Path | Purpose |
| --- | --- |
| [frontend/src/](frontend/src/) | React and TypeScript starter interface |
| [frontend/package.json](frontend/package.json) | Frontend dependencies and scripts |
| [backend/main.py](backend/main.py) | Minimal FastAPI service |
| [backend/requirements.txt](backend/requirements.txt) | Backend dependencies |

## Planned development

1. Build an input form and a draft-preview interface.
2. Define a validated request/response contract and connect the client to the API.
3. Add configurable, server-side language-model integration and clear error handling.
4. Add workflow tests and maintain human review before any external communication.

**Status:** initial scaffold; not a finished AI email product.
