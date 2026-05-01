# OmniTrainer — MultiModal Customer Service Trainer

AI-powered content moderation system for customer service interactions at the fictional **ACME Enterprise**. A trainee agent chats with an LLM-simulated customer (complaining about the *ACME Power Widget Pro*); every text and media message is moderated before it reaches the customer.

## Architecture

- **Moderation agents** ([multimodal_moderation/agents](multimodal_moderation/agents)) — one Gemini-backed agent per modality (text, image, video, audio), each returning a structured `ModerationResult`.
- **Customer agent** ([multimodal_moderation/agents/customer_agent.py](multimodal_moderation/agents/customer_agent.py)) — LLM playing the angry ACME customer.
- **FastAPI backend** ([multimodal_moderation/fastapi_app.py](multimodal_moderation/fastapi_app.py)) — `/api/v1/moderate_*` endpoints, bearer-token auth.
- **Gradio frontend** ([multimodal_moderation/gradio_app.py](multimodal_moderation/gradio_app.py)) — multimodal chat UI.
- **Phoenix tracing** ([multimodal_moderation/tracing.py](multimodal_moderation/tracing.py)) — OpenTelemetry spans for `conversation`, `chat_turn`, `moderate_*`.

## Setup

Requires Python `>= 3.12` and [uv](https://github.com/astral-sh/uv).

```bash
uv sync --dev
uv pip install -e .
cp env.example .env   # then fill in GEMINI_API_KEY and USER_API_KEY
```

## Run

```bash
uv run multimodal-moderation
```

| Service | URL |
|---|---|
| Gradio chat | <http://localhost:7860> |
| FastAPI docs | <http://localhost:8000/docs> |
| Phoenix tracing | <http://localhost:6006/projects> |

## Tests & evals

```bash
uv run pytest tests/ -vv

uv run evals/text/test_cases.py
uv run evals/image/test_cases.py
uv run evals/audio/test_cases.py
uv run evals/video/test_cases.py
```

## License

MIT
