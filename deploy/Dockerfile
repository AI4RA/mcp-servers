FROM python:3.12-slim
COPY --from=ghcr.io/astral-sh/uv:latest /uv /usr/local/bin/uv
WORKDIR /app
COPY pyproject.toml uv.lock ./
RUN uv sync --frozen --no-dev --no-install-project
COPY mcp_servers ./mcp_servers
RUN uv sync --frozen --no-dev
ENV MCP_SERVERS_HOST=0.0.0.0 MCP_SERVERS_PORT=8000
EXPOSE 8000
CMD ["uv", "run", "--no-sync", "mcp-servers"]
