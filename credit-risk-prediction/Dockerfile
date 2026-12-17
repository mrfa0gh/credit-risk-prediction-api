FROM python:3.13-slim

COPY --from=ghcr.io/astral-sh/uv:0.13.14 /uv /uvx /bin/

WORKDIR /app

COPY pyproject.toml uv.lock ./
RUN uv sync --locked --no-install-project

COPY README.md ./
COPY src/ src/
RUN uv sync --locked

COPY model/ model/

ENV PATH="/app/.venv/bin:$PATH"

EXPOSE 8000

CMD ["fastapi", "run", "src/credit_risk_prediction/api.py"]