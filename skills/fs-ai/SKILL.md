---
name: fs-ai
description: Build and troubleshoot full-stack AI apps with Python (FastAPI, Pydantic, OpenAI SDK) backends and TypeScript (Next.js, React) frontends. Use for model integration, structured outputs, tool schemas, streaming, and their tests.
---

# fs-ai

**Defaults:** FastAPI + Pydantic v2 + `uvicorn`, official `openai` SDK, `uv`. Next.js App Router (Server Components), React, Tailwind. Repo-pinned versions win.

## Workflow

1. Gather provider, model, dependencies, prompts, tool schemas, and data flow.
2. Verify versions and SDK method/parameter names against official docs and registries.
3. Make minimal changes to model params, structured outputs, or endpoints.
4. Unit-test deterministic paths with mocked model calls.

## Diagnostics

Run each independently (one failure shouldn't hide the rest):

```bash
uv run python --version
uv pip list
uv run pytest
uv run ruff check .
uv run mypy .
pnpm run lint    # or npm
pnpm run build
pnpm test
```

List AI env var names, never values: bash `env | grep -E 'OPENAI|MODEL|API_KEY' | cut -d= -f1`; PowerShell `(Get-ChildItem Env: | Where-Object Name -match 'OPENAI|MODEL|API_KEY').Name`.

## Rules

- Never commit API keys, tokens, secret prompts, or private fixtures.
- No live model calls in unit tests; gate smoke tests behind `RUN_LIVE_TESTS=1`.
- Structured outputs via Pydantic models (`response_format` / `parse`); handle malformed responses.
- Tool definitions narrow and deterministic; log without secrets. Tool schema and parser tests must pass.
- Streaming endpoints (`StreamingResponse`, AI SDK) handle client disconnects.
