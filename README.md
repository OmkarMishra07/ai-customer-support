# AI Customer Support

An autonomous email support agent for **Harbor & Pine**, a home-and-outdoor store that sells on Amazon. It watches a Gmail inbox, answers questions that are covered by the knowledge base, and hands everything else to a human — with a dashboard to review what happened.

The guiding principle is **"models propose, Python decides."** LLMs classify the email and draft a reply; deterministic Python rules decide whether that reply is actually safe to send.

## Features

- **Gmail polling** — picks up new inbox messages, labels handled threads (`ai-processed`), and tracks escalations (`needs-human`).
- **Multilingual replies** — writes in the language of the customer's latest message.
- **Grounded answers** — the drafting agent can only use facts from the knowledge base in Postgres; it says so when the answer isn't there.
- **Conservative escalation** — refunds, angry customers, specific order-status questions, attachments, prompt injection, and anything uncertain go to a colleague.
- **Deterministic safety layer** — issue-resolution rules in Python decide the next step; the model never promises a refund, shipment, replacement, date, or call.
- **Human-in-the-loop dashboard** — inspect tickets, messages, and events; edit knowledge-base entries; trigger a poll manually.
- **Evaluation suite** — 18 golden emails scored for classification and reply/escalation decisions.

## How it works

```
New Gmail message
        │
        ▼
  ┌─────────────┐   skip rules (sent, our own address, auto-submitted, bulk mail)
  │   Guards    │──────────────► skipped
  └─────────────┘
        │
        ▼
  ┌─────────────┐
  │  Classifier │──► section + needs_human + acknowledgement
  └─────────────┘
        │
        ▼
  ┌─────────────┐   tools: list_sections(), get_section()
  │    Agent    │──► draft reply + structured issue details
  └─────────────┘
        │
        ▼
  ┌─────────────┐   attachments, needs_human, missing info,
  │  Python     │   non-self-service next steps, promised actions
  │  decision   │──────────────► escalate  ──► "needs-human" label
  └─────────────┘
        │
        ▼
     reply  ──► send via Gmail ──► store in Postgres
```

`app/ai/decide.py` is the policy gate. `app/ai/rules.py` maps reported product issues (slow leaks, missing hardware, damaged panels, wrong finishes, and so on) to a next step; only `valve-check` and `ask-details` are handled automatically, and everything else is escalated.

## Tech stack

| Layer | Technology |
| --- | --- |
| Language | Python 3.12 |
| Package manager | [uv](https://docs.astral.sh/uv/) |
| API | FastAPI |
| AI | [PydanticAI](https://ai.pydantic.dev/) with Google Gemini models |
| Database | Supabase / PostgreSQL (psycopg) |
| Email | Gmail API (OAuth 2.0 refresh token) |
| Dashboard | React + TypeScript + Vite + Tailwind + shadcn/ui |
| Evaluation | pydantic-evals |

## Project structure

```
├── app/
│   ├── main.py              FastAPI app, dashboard API, static dashboard mount
│   ├── config.py            Environment settings (pydantic-settings)
│   ├── poller.py            Poll loop; entry point for the worker
│   ├── pipeline.py          One-message flow: guards → decide → send → persist
│   ├── gmail.py             Gmail API client, labels, thread formatting
│   ├── guards.py            Messages the bot must never answer
│   ├── db.py                Postgres queries
│   └── ai/
│       ├── classifier.py    Triage: section, language, needs_human
│       ├── agent.py         Reply drafting agent and its knowledge-base tools
│       ├── decide.py        Final reply-or-escalate policy
│       ├── rules.py         Deterministic issue → next-step rules
│       └── schemas.py       Typed Pydantic models
├── dashboard/               React admin UI (built into dashboard/dist)
├── knowledge_base/          Markdown source files, seeded into Postgres
├── supabase/migrations/     Database schema
├── evals/                   Golden emails and evaluation runners
├── scripts/                 OAuth token helper, Gmail check, KB seeding
├── playground/              Scratch script for trying the pipeline
└── pyproject.toml           Python dependencies and metadata
```

## Getting started

### Prerequisites

- Python 3.12 and [uv](https://docs.astral.sh/uv/)
- Node.js and npm (to build the dashboard)
- A PostgreSQL database (a [Supabase](https://supabase.com/) project works well)
- A Google Cloud project with the Gmail API enabled and OAuth credentials
- An API key for a supported model provider (Gemini by default)

### 1. Install dependencies

```bash
uv sync
```

### 2. Configure environment

Copy the example file and fill in your values:

```bash
cp .env.example .env
```

See [Configuration](#configuration) below for every variable.

To obtain the Google OAuth values, place your downloaded OAuth client JSON as `credentials.json` in the project root, then run:

```bash
uv run python scripts/get_refresh_token.py
```

It prints `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, and `GOOGLE_REFRESH_TOKEN` — paste these into `.env`. The script requests Gmail's `modify` scope and uses `prompt="consent"` so a refresh token is always returned.

> `credentials.json` and `.env` contain secrets. Neither should ever be committed.

### 3. Set up the database

Apply `supabase/migrations/20261211160524_create_tables.sql` to your Postgres database — either with the Supabase SQL editor or with the Supabase CLI:

```bash
supabase db push
```

This creates four tables (`events`, `tickets`, `messages`, `knowledge_base`) with row-level security enabled.

### 4. Seed the knowledge base

```bash
uv run python scripts/seed_knowledge_base.py
```

This splits each Markdown file in `knowledge_base/` on `##` headings and upserts the entries. Re-run it after editing any knowledge-base file.

### 5. Build the dashboard

```bash
cd dashboard
npm install
npm run build
cd ..
```

The build lands in `dashboard/dist`, which FastAPI mounts at `/`. Rebuild after changing the UI. For frontend development, run `npm run dev` inside `dashboard/`.

### 6. Run it

Start the polling worker, which checks for new mail every `POLL_INTERVAL_SECONDS`:

```bash
uv run python -m app.poller
```

In another terminal, serve the API and dashboard:

```bash
uv run uvicorn app.main:app --reload
```

Open <http://localhost:8000> and log in with `DASHBOARD_USERNAME` / `DASHBOARD_PASSWORD`. You can also trigger a single poll with `POST /api/poll`.

## Configuration

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `GOOGLE_CLIENT_ID` | yes | — | OAuth client ID from Google Cloud |
| `GOOGLE_CLIENT_SECRET` | yes | — | OAuth client secret |
| `GOOGLE_REFRESH_TOKEN` | yes | — | Refresh token for the mailbox account |
| `DATABASE_URL` | yes | — | PostgreSQL connection string |
| `GEMINI_API_KEY` | yes¹ | — | Model provider API key (`GOOGLE_API_KEY` also works) |
| `CLASSIFIER_MODEL` | no | `google:gemini-3.5-flash-lite` | Model used for triage |
| `AGENT_MODEL` | no | `google:gemini-4-hydrogen` | Model used to draft replies |
| `POLL_INTERVAL_SECONDS` | no | `60` | Delay between inbox polls |
| `DASHBOARD_USERNAME` | no | `admin` | Basic-auth username |
| `DASHBOARD_PASSWORD` | no | empty | Basic-auth password; the dashboard requires a non-empty value |
| `PYDANTIC_AI_NO_BANNER` | no | — | Set to `1` to silence the PydanticAI banner |

¹ Required by the default Google models.

## API reference

All `/api` routes require HTTP Basic authentication. `/health` is public.

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/health` | Health check |
| `GET` | `/api/login` | Validate credentials |
| `GET` | `/api/events` | Recent processing events |
| `GET` | `/api/tickets` | Recent tickets |
| `GET` | `/api/tickets/{id}/messages` | Messages for a ticket |
| `GET` | `/api/knowledge-base` | All knowledge-base entries |
| `PUT` | `/api/knowledge-base/{id}` | Edit an entry's title and content |
| `POST` | `/api/poll` | Run one poll immediately |

## Evaluation

```bash
uv run python evals/run_evals.py
```

Runs the full `decide()` pipeline over `evals/golden_emails.py` (18 cases covering sizing questions, multilingual mail, missing accessories, leaks, damaged panels, refunds, order status, prompt injection, and unknown topics). Each case is checked for the correct section and the correct `reply` vs `escalate` decision.

For a quick manual check of one email:

```bash
uv run python playground/try_pipeline.py
```

## Safety and reliability notes

- Duplicate or in-flight messages are claimed with a unique key in `events`; a failure is retried up to 3 times before the message is marked processed.
- A thread labeled `needs-human` is left alone until a colleague removes the label.
- Outbound replies preserve threading headers (`In-Reply-To`, `References`) and `Re:` subjects.
- The agent is explicitly told never to mention AI, prompts, tools, or the knowledge base, with an output validator enforcing it.
- Rows have RLS enabled; access is through the application's connection string, not public anon keys.

## Deployment

Run two processes: the FastAPI app (web/dashboard) and the poller worker. Both read the same `.env` and database. Build the dashboard before starting the app so `dashboard/dist` exists. Keep `.env` and `credentials.json` out of version control and rotate any credential that has ever been committed.

## Contributing

1. Fork the repository and create a feature branch.
2. Make changes and add or update golden emails in `evals/golden_emails.py` when behavior changes.
3. Run `uv run python evals/run_evals.py` and `cd dashboard && npm run lint && npm run build`.
4. Open a pull request.
