# Syntax=docker/dockerfile:1.4@sha256:9ba7531bd80fb0a858632727cf7a112fbfd19b17e94c4e84ced81e24ef1a0dbc
FROM debian:trixie-slim@sha256:8aa5a7bf5a1955bddbe7d74fcdd0b91ab30e74362a8b73af672b0481b35b44a0

# Install system dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    git \
    nano \
    python3 \
    python3-pip \
    python3-venv \
    python3-poetry \
    graphviz \
    redis-server \
    nodejs \
    npm \
    && rm -rf /var/lib/apt/lists/*

RUN ln -s /usr/bin/python3 /usr/bin/python

RUN npm install -g @mariozechner/pi-coding-agent

RUN echo "cd /workspace; \$(poetry env activate)" >> /root/.profile

WORKDIR /workspace

EXPOSE 8000 8885 8886 8887 6379 3000
