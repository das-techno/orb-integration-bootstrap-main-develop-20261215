# Bootstrap Integration Test

End-to-end main-develop branching test

- **Project Slug**: `orb-integration-bootstrap-main-develop-20261215`
- **Package Identifier**: `bootstrap_integration_test`
- **Python**: 3.12
- **Package Manager**: uv
- **Authentication Enabled**: True
- **Multi-tenancy Enabled**: True

## Local Development

```bash
uv sync
cp .env.example .env
uv run alembic upgrade head
uv run uvicorn app.main:app --reload
```

## Docker Compose

```bash
cp .env.example .env
docker compose up --build
```

## Quality Checks & Tests

```bash
uv run ruff check .
uv run ruff format --check .
uv run pytest
```
