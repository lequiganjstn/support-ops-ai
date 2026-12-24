# SupportOps AI

An AI customer support pipeline built in **n8n** for **TindaTech**, a fictional online shop. It classifies incoming tickets, searches a knowledge base, drafts a reply, then uses business rules to send it, hold it for human review or escalate it.

> All customer data in this project is simulated.

## Features

- **Retrieval-augmented replies** grounded in a small help-article knowledge base
- **Structured AI output**: category, priority, sentiment, confidence and draft reply
- **Rule-based guardrails**: the model suggests, the code decides
- **Human-in-the-loop** review desk for sensitive or uncertain tickets
- **Error alerts** and a **daily report** on Telegram
- **Evaluation workflow** that checks category and routing against expected answers

## Architecture

```mermaid
flowchart LR
    A[Support form] --> B[Save ticket]
    B --> C[AI Brain: search, classify, draft]
    K[Knowledge Loader] --> V[(Vector store)]
    V --> C
    C --> D{Route}
    D -->|auto| E[Email reply]
    D -->|review| F[Telegram alert]
    D -->|escalate| G[Urgent alert]
    F --> H[Review desk]
    G --> H
    H -->|approve| E
```

## Tech stack

| Part | Tool |
| --- | --- |
| Automation | n8n (self-hosted with Docker) |
| Chat model | Google Gemini Helium |
| Embeddings | gemini-embedding-2 |
| Knowledge base | n8n Simple Vector Store (in memory) |
| Ticket database | n8n Data tables |
| Notifications | Telegram Bot API |
| Email | Gmail SMTP |

## Workflows

| File | Purpose |
| --- | --- |
| `01-knowledge-loader.json` | Loads help articles into the vector store |
| `02-ai-brain.json` | Searches, classifies, drafts and routes |
| `03-ticket-intake.json` | Receives tickets and acts on the route |
| `04-review-desk.json` | Approves or rejects held tickets |
| `05-error-handler.json` | Sends failure alerts |
| `06-daily-report.json` | Sends ticket metrics at 6 PM |
| `07-evaluation.json` | Runs the test cases |

## Setup

1. Run n8n with Docker, with a volume mounted at `/home/node/.n8n`.
2. Import the files in `workflows/`.
3. Create these credentials: Google Gemini API, Telegram bot, Gmail SMTP (app password) and Basic Auth for the review desk.
4. Create a Data table named `tickets` with these columns. All are String except `confidence` (Number):
   `ticketId`, `name`, `email`, `subject`, `message`, `category`, `priority`, `sentiment`, `route`, `draft`, `reason`, `status`, `confidence`
5. In each workflow, reselect your credentials, the data table and any sub-workflow or error workflow.
6. Replace `YOUR_CHAT_ID` and `YOUR_EMAIL` with your own values.
7. Run `01-knowledge-loader`. Repeat this after every n8n restart.
8. Publish workflows 2 to 6, then open the Production URL of the ticket intake form.

## Routing rules

| Route | When |
| --- | --- |
| Escalate | Urgent priority or angry customer |
| Review | Answer not in the knowledge base, low confidence, weak search match, refund, warranty or other category, high priority, or possible prompt injection |
| Auto | Passes every check |

## Limitations

- The knowledge base is lost when n8n restarts.
- The forms run on localhost only.
- The test set has only 8 cases.
- The prompt injection check is a simple keyword filter and can be bypassed.

## Possible improvements

- Persistent vector database
- Load articles from Google Drive
- Duplicate ticket detection
- A larger test set
