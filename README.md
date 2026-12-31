# Customer Support Automation

An AI-powered customer support platform that automates email handling, answers common enquiries, and escalates complex requests to human support when needed.

## Overview

AI Customer Support uses Gmail, Supabase, and Anthropic models through Pydantic AI to automate email support for Harbor & Pine, a fictional home and outdoor seller on Amazon. It checks the inbox, classifies each email, searches a support knowledge base, and either replies in the email thread or hands the request to a person. You can review tickets and events, and update the knowledge base through a dashboard running on your own server.

## Key Features

- **Gmail Poller:** Checks for new messages on a configurable interval and labels messages it has handled.
- **Python Guards:** Skips sent mail, messages from the support account, auto-submitted mail, and bulk or list mail.
- **Two-Stage AI Pipeline:** Uses an Anthropic Haiku model for classification and a larger Anthropic model to draft replies with knowledge-base tools.
- **Code-Owned Decisions:** Python applies escalation and issue-resolution rules; the model proposes, code decides.
- **Knowledge Base:** Stores support guidance for paddle boards, shelving, returns and warranty, and shipping in Supabase.
- **Human Handoff:** Sends an acknowledgement and adds the `needs-human` label when a person should take over.
- **Support Dashboard:** Reviews events and tickets, inspects message history, and edits knowledge-base entries.
- **Golden-Email Evaluations:** Checks expected support categories and reply-or-escalate decisions.

## Tech Stack

### Frontend

- Framework: React 19
- Build Tool: Vite
- Routing: React Router DOM
- Styling: Tailwind CSS 4
- Components: Radix UI
- Access: Served through FastAPI; intended to be accessed through an SSH tunnel

### Backend

- API: FastAPI
- Runtime: Python 3.13
- AI Framework: Pydantic AI
- Email: Gmail API
- Database: Supabase (PostgreSQL)
- Database Driver: psycopg
- Package Management: uv

### AI/ML Models

- Classification: Anthropic Haiku through Pydantic AI
- Reply generation: Larger Anthropic model through Pydantic AI, with tools to read the knowledge base
- Defaults: `anthropic:claude-haiku-5-5` classifier and `anthropic:claude-sonnet-5` support agent
- Decision policy: Python guards, issue-resolution rules, and escalation checks

### DevOps

- Containerization: Docker
- Orchestration: Docker Compose
- Dashboard Build: Node.js 22
- Evaluation: Pydantic Evals
- Configuration: Environment variables
- Deployment target: Self-hosted AWS EC2 instance
- Network access: Firewall allows SSH only from the operator's IP; dashboard access uses an SSH tunnel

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

![AI Customer Support architecture overview](./dashboard/src/assets/architecture-overview.png)

## Architecture Flow

1. The poller checks Gmail on its configured interval, typically every 30 to 600 seconds.
2. Plain Python guards skip messages the bot must not answer, and a processing event is created in Supabase.
3. The Haiku classifier selects a support category and identifies requests that need a person.
4. The support agent uses tools to read relevant knowledge-base entries and drafts a structured reply.
5. Python applies the final decision using the classification, agent output, attachment status, and issue-resolution rules. The model proposes; code decides.
6. For safe requests, the response is sent in the original Gmail thread. For handoffs, the customer receives an acknowledgement and the message gets the `needs-human` label.
7. Processing events, tickets, and ticket messages are stored in Supabase; the dashboard uses FastAPI to review and manage them.
8. Docker Compose runs the API and poller on the EC2 host. The API binds to localhost, so the dashboard is accessed through an SSH tunnel rather than a public web port.

## Supported Support Topics

Harbor & Pine's support knowledge covers the following products and topics:

- **Inflatable paddle boards:** 10'6", 11', and 12'6" sizes selected by rider weight; support includes inflation, leaks, fins, pumps, paddles, and leashes.
- **Flat-pack shelving:** 3-shelf and 5-shelf bookcases, 2x2 and 3x3 cube units, in natural oak, white, black, and walnut; support includes assembly, panels, hardware, and finishes.
- **Returns and warranty:** Returns, refunds, and warranty questions.
- **Shipping:** Delivery and replacement-part shipping information.
- **Other:** Topics not covered by the listed support sections.

Requests involving refunds, order-specific delivery status, safety concerns, attachments, or other escalation rules are routed to a human.

## Environment Variables

Copy `.env.example` to `.env` and configure the following:

| Variable | Description |
| --- | --- |
| `GOOGLE_CLIENT_ID` | Google OAuth client ID |
| `GOOGLE_CLIENT_SECRET` | Google OAuth client secret |
| `GOOGLE_REFRESH_TOKEN` | Gmail OAuth refresh token |
| `DATABASE_URL` | PostgreSQL connection URL |
| `ANTHROPIC_API_KEY` | Anthropic API key |
| `CLASSIFIER_MODEL` | Pydantic AI model used for message classification |
| `AGENT_MODEL` | Pydantic AI model used to draft customer replies |
| `POLL_INTERVAL_SECONDS` | Delay between inbox polling cycles |
| `DASHBOARD_USERNAME` | HTTP Basic username for dashboard API access |
| `DASHBOARD_PASSWORD` | HTTP Basic password; must be non-empty for authenticated API access |
| `PYDANTIC_AI_NO_BANNER` | Set to `1` to disable the Pydantic AI startup banner |

## Performance Optimizations

- Add an order lookup tool, so the agent can check delivery dates instead of escalating them.
- Grow the golden set with every email the system gets wrong.
- Gmail messages are fetched in batches of up to 10 per polling cycle; the polling interval is configurable.
- The `messages.ticket_id` database index supports ticket message lookups.
- Unique database constraints and event claims prevent duplicate message processing.
- Processing failures are retried up to three attempts, and a failure on one message does not stop the poller from processing other messages in the batch.

## Acknowledgements

This project was developed as a hands-on learning project inspired by a tutorial from Creator / DataLumina. AWS EC2 and Docker were adapted for deployment approach in this self-hosted environment.
