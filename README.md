# Kartify

Kartify is a small Streamlit customer-support application for a machine-learning class. It uses an OpenAI-powered language model to answer questions about orders stored in a local SQLite database.

> **AI-powered order query assistant**

This project is primarily an example of an AI application and workflow—not a model-training project. It demonstrates how a general-purpose language model can be connected to authoritative application data, constrained with business rules, evaluated, and wrapped in safety checks.

## Application design

```mermaid
flowchart TD
    U[Customer] --> APP[Streamlit app]
    APP --> WF[Order support workflow]
    WF <--> DB[(SQLite order database)]
    WF --> SDK[LangChain / OpenAI SDK]
    ENV[API key + base URL] --> SDK
    SDK --> API[Configured model endpoint]
    API --> SDK
    SDK --> WF
    WF --> APP

    D[Dockerfile] -. packages .-> C[Container]
    C -. runs .-> APP
```

### API configuration and requests

The app does not handle the API key or base URL directly. When it creates the `ChatOpenAI` clients in [`app.py:30`](app.py#L30) and [`app.py:31`](app.py#L31), the LangChain/OpenAI libraries pick up those settings automatically. The app sends model requests through `.invoke()`; the SDK adds the API key to each request, while the base URL tells it where to send the request. A custom base URL therefore receives the API key, so use only a URL you trust.

## End-to-end request flow

1. The user enters a customer ID. Streamlit queries `kartify.db` and displays that customer's orders.
2. The user selects an order and starts a chat session.
3. The intent classifier categorizes each message as an order question, escalation, conversation exit, or unrelated/unsafe request.
4. For an order question, the agent can call `fetch_order_details(order_id)`.
5. The tool validates the order ID and uses a parameterized SQL query to retrieve the order from SQLite.
6. The LLM produces a concise answer using the returned order context and the business rules in the system prompt.
7. A second model evaluates the answer for groundedness and precision. A low score routes the request back to the order agent for another attempt.
8. Output and conversation guards can replace a response with a support-escalation message.
9. The accepted response and conversation history are retained in Streamlit session state and shown in the chat UI.

## Responsibilities of each file

| File | Responsibility |
| --- | --- |
| [`app.py`](app.py) | Streamlit UI, session state, SQLite access, LLM calls, LangGraph workflow, prompts, evaluation, and guardrails |
| [`kartify.db`](kartify.db) | SQLite fixture containing the `orders` table and customer/order data |
| [`requirements.txt`](requirements.txt) | Python dependency list, including Streamlit, LangGraph, LangChain, pandas, and OpenAI integrations |
| [`Dockerfile`](Dockerfile) | Reproducible container build, non-root runtime user, port configuration, and Streamlit startup command |

## What the database contains

The `orders` table contains fields for:

- customer and order identifiers
- product and price
- payment and fulfillment status
- tracking number, carrier, and shipping dates
- expected and actual delivery dates
- return, replacement, and warranty policies

The database is the source of truth for order-specific facts. The model is expected to retrieve those facts through the SQL tool rather than inventing them from general knowledge.

## ML and AI concepts illustrated

Kartify does not train a model and does not contain a custom inference model. It demonstrates several patterns used to build applications around foundation models:

- **Prompting:** system instructions define the agent's role, response style, and business policies.
- **Tool calling:** the model requests order data through `fetch_order_details`.
- **Grounding:** the response is based on retrieved SQLite data.
- **Workflow orchestration:** LangGraph represents routing, retries, checks, and terminal states as a state machine.
- **Model-based evaluation:** GPT-4o scores groundedness and precision.
- **Guardrails:** intent, output-safety, and conversation-monitor checks constrain behavior.
- **Short-term memory:** Streamlit session state stores the current conversation.

The conceptual difference from a raw LLM integration is:

```text
Raw integration:       question -> model -> answer
Kartify: question -> routing -> data retrieval -> answer -> evaluation
                 -> safety checks -> memory -> response
```

## Running locally

### Without Docker

Before installing the dependencies, create and activate a virtual environment from the project directory.

Linux (Bash):

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Windows (PowerShell):

```powershell
python3 -m venv .venv
.venv\Scripts\Activate.ps1
```

The application reads the API key and optional base URL from the environment used by the OpenAI client.

In Bash:

```bash
export OPENAI_API_KEY="your-api-key"
export OPENAI_BASE_URL="your-base-url"  # optional, defaults to https://api.openai.com/v1

pip install -r requirements.txt
streamlit run app.py
```

In PowerShell:

```powershell
$env:OPENAI_API_KEY = "your-api-key"
$env:OPENAI_BASE_URL = "your-base-url"

pip install -r requirements.txt
streamlit run app.py
```

### With Docker

```bash
docker build -t kartify .
docker run --rm -p 8501:8501 -e OPENAI_API_KEY="$OPENAI_API_KEY" kartify
```

Open <http://localhost:8501> in a browser.

The container starts with:

```bash
streamlit run app.py --server.port=${PORT:-8501} --server.address=0.0.0.0
```

This supports local Docker execution on port `8501` and platforms that inject a `PORT` environment variable.

## Operational notes

- The Dockerfile uses `python:3.12-slim`, installs dependencies, creates a non-root `appuser`, and copies the application and SQLite fixture into the image.
- `kartify.db` is packaged into the container. It is suitable for a classroom/demo fixture, but it is not a durable production database: changes disappear when the container is replaced unless data is stored externally.
- The application makes multiple LLM calls per user turn: intent classification, answer generation, evaluation, and safety/conversation checks. This affects latency, token usage, and cost.
- The retry path can invoke the order agent again when evaluation scores are below `0.75`; production systems should also monitor retry counts and model/API failures.
- Secrets should be supplied through the deployment environment or a secret manager, never committed to the repository.
- The LLM is not an authorization boundary. A production version would need stronger server-side validation that the selected customer is permitted to access the selected order.

## Project takeaway

Kartify shows that useful and safer AI behavior comes from the surrounding software system as much as from the language model. The model supplies language understanding and generation; the application supplies identity context, data access, workflow control, evaluation, safety behavior, and deployment packaging.
