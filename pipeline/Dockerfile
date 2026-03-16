FROM python:3.13.11-slim

# Copy uv binary from official uv image (multi-stage build pattern)
COPY --from=ghcr.io/astral-sh/uv:latest /uv /bin/

WORKDIR /code

#this sets where the python environment will come from
ENV PATH="/code/.venv/bin:$PATH"

COPY pyproject.toml uv.lock .python-version ./

#ensures environment in container is the same as venv 
RUN uv sync --locked

COPY ingest_data.py . 

ENTRYPOINT [ "python", "ingest_data.py"]