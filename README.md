# Multimodal Moderation

A content moderation service for customer support conversations. Specialized
Gemini agents check text, images, audio and video and return typed Pydantic
results with flags and a rationale. A Gradio interface connects the moderation
API to a simulated customer, with OpenTelemetry traces exported to Arize Phoenix.

## Features

- Required boolean flags and rationale for each modality.
- Checks for personal information, hostile tone, visual quality and disturbing content.
- One moderation decision per text or file, reused for blocking and feedback.
- Conversation context retained across accepted turns.
- FastAPI endpoints, Gradio chat, Phoenix tracing and Pydantic Evals.

## Screenshots

### Moderated conversation

The Gradio app retains conversation context across customer replies. A flagged
message is blocked, and its rationale appears in the chat and feedback panel.

![Gradio conversation with two customer replies, a blocked message, and its moderation rationale](docs/screenshots/app-conversation.png)

### Phoenix traces

Phoenix groups moderation and feedback spans under chat turns and a conversation
with a session ID. This captured run also includes a moderation service error.

![Phoenix trace tree showing conversation, chat_turn, moderate_text, and feedback spans alongside the session ID](docs/screenshots/phoenix-traces.png)

## Setup

Requires Python 3.12 or later, uv, and a Gemini API key.

```bash
cd starter
uv sync
cp env.example .env
```

Set GEMINI_API_KEY to your Google AI Studio key and USER_API_KEY to a local
application access token. Configure the model names if needed.

```bash
uv run multimodal-moderation
```

Open the chat at http://localhost:7860, the API reference at
http://localhost:8000/docs, and Phoenix at http://localhost:6006.

## Tests

```bash
uv run pytest tests/ -vv --ignore=tests/test_env_setup.py
```

The core suite has 45 tests. The separate environment tests require a populated
.env file and make real Gemini requests.

## Evaluations

```bash
uv run evals/text/test_cases.py
uv run evals/image/test_cases.py
uv run evals/audio/test_cases.py
uv run evals/video/test_cases.py
```

Evaluation cases compare structured flags with expected results and assess
rationales using an LLM judge. Scores measure model behaviour and can vary.

## Structure

| Path | Purpose |
| --- | --- |
| starter/multimodal_moderation/agents | Modality agents and customer agent |
| starter/multimodal_moderation/types | Structured moderation models |
| starter/multimodal_moderation/gradio_app.py | Chat UI and moderation flow |
| starter/multimodal_moderation/fastapi_app.py | HTTP API |
| starter/multimodal_moderation/tracing.py | OpenTelemetry and Phoenix setup |
| starter/tests | Unit and environment tests |
| starter/evals | Evaluation cases, evaluators and sample media |
