# AI Customer Support

An AI-powered email support platform that monitors a Gmail inbox, generates replies from a knowledge base, and escalates messages that require human review.

## Overview

AI Customer Support uses Pydantic AI agents to classify customer emails and produce grounded replies. It stores tickets and processing events in PostgreSQL, sends responses through Gmail, and provides a React dashboard for reviewing activity and managing support knowledge.

## Key Features

- **Gmail Processing:** Polls an inbox for new messages and replies within existing email threads.
- **AI Classification:** Categorizes messages into paddle board, shelving, returns and warranty, shipping, or other support topics.
- **Knowledge-Based Replies:** Generates answers from curated Markdown knowledge sections stored in PostgreSQL.
- **Human Escalation:** Routes refunds, safety issues, attachments, unknown topics, and sensitive requests for human review.
- **Gmail Labels:** Adds `ai-processed` and `needs-human` labels to processed messages.
- **Support Dashboard:** Reviews events and tickets, inspects message history, and edits knowledge-base entries.
- **Duplicate Protection:** Uses Gmail message IDs and database event claims to prevent repeated processing.
- **Golden-Email Evaluations:** Tests classification and reply-versus-escalation behavior.

## Tech Stack

### Frontend

- Framework: React 19
- Build Tool: Vite
- Routing: React Router DOM
- Styling: Tailwind CSS 4
- Components: Radix UI
- Authentication: HTTP Basic authentication

### Backend

- Compute: FastAPI
- Runtime: Python 3.13
- AI Framework: Pydantic AI
- Email: Gmail API
- Database: PostgreSQL or Supabase
- Database Driver: psycopg
- Package Management: uv

### AI/ML Models

- Classifier: Configurable Pydantic AI Anthropic model
- Support Agent: Configurable Pydantic AI Anthropic model
- Default Classifier: `anthropic:claude-haiku-5-5`
- Default Support Agent: `anthropic:claude-sonnet-5-5`
- Deterministic Rules: Python-based issue and escalation decisions

### DevOps

- Containerization: Docker
- Orchestration: Docker Compose
- Dashboard Build: Node.js 22
- Evaluation: Pydantic Evals
- Configuration: Environment variables

## Project Structure

```text
AI-Customer-Support/
├── app/
│   ├── ai/                 # Classification, reply generation, and escalation rules
│   ├── config.py           # Environment-based settings
│   ├── db.py               # PostgreSQL access
│   ├── gmail.py            # Gmail API integration
│   ├── main.py             # FastAPI application
│   ├── pipeline.py         # Email processing pipeline
│   └── poller.py           # Background inbox poller
├── dashboard/
│   ├── src/                # React dashboard
│   └── package.json        # Frontend dependencies and scripts
├── evals/
│   ├── golden_emails.py    # Representative evaluation cases
│   └── run_evals.py        # Pydantic Evals runner
├── knowledge_base/         # Markdown support knowledge
├── scripts/
│   ├── get_refresh_token.py
│   ├── gmail_check.py
│   └── seed_knowledge_base.py
├── supabase/
│   └── migrations/         # PostgreSQL schema
├── docker-compose.yml      # API and poller services
├── Dockerfile              # Backend and dashboard container build
└── pyproject.toml          # Python dependencies
```

## Architecture Overview

![AI Customer Support architecture overview](assets/architecture-overview.png)

## Architecture Flow

1. The poller checks Gmail for messages outside the `ai-processed` label.
2. The processing pipeline validates the sender and message and creates a database event.
3. The classifier identifies the support section and whether the message requires a human.
4. The support agent retrieves relevant knowledge-base entries and writes a reply.
5. Deterministic rules can escalate the request based on attachments, issue details, missing information, or promised actions.
6. Safe replies are sent through Gmail and saved as outgoing messages.
7. Escalated threads receive the `needs-human` label and are recorded in the dashboard.
8. The dashboard serves events, tickets, message history, and editable knowledge-base entries from FastAPI.
