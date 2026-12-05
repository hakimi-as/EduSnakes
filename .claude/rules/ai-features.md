---
paths:
  - "**/*.py"
  - "**/requirements.txt"
  - "**/Procfile"
  - "**/*ocr*"
  - "**/*speech*"
  - "**/*recogni*"
---

# AI / ML features and services

## Design
- Every AI-backed feature has a working fallback: on-device matching if the server is down, manual controls if the mic is denied, manual entry if OCR fails. The feature must degrade, not crash.
- Prefer on-device inference (ML Kit, Web Speech API) first; call a server only when accuracy requires it.
- Treat model output as untrusted input: validate type, shape and bounds before use, and apply a confidence threshold before acting.
- Show confidence and top candidates, not a single opaque answer. For health, religious, financial or safety-relevant results, show the source and never present a guess as fact.
- Throttle and buffer sensor streams (camera frames, audio) so the UI thread isn't flooded.
- Camera, mic and location data are processed minimally and not stored without explicit consent.

## Python services (FastAPI)
- Expose `GET /health`. Load heavy data and models once at startup, not per request.
- Authenticate with an `API_KEY` env var; configure everything via environment, never literals.
- Pin dependencies in `requirements.txt`; deploy command lives in a `Procfile` or platform config.
- Type-hint public functions and use Pydantic models for request and response bodies.
- Keep offline data pipelines (dataset download, feature extraction, uploads) in their own folder with their own README. The app never runs them.

```bash
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
ruff check . && pytest
```

## Calling the Claude / Anthropic API
- Keep keys server-side; never ship them in client code.
- Use current model IDs from the docs, not remembered ones. Stream long outputs. Set `max_tokens` deliberately.
- Cache stable prompt prefixes (prompt caching) and cap retries with backoff.
- Parse structured output defensively; handle refusals, truncation (`stop_reason`) and API errors with a user-facing fallback.
