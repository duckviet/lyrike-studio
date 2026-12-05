FROM python:3.11-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PYTHONPATH=/app

RUN apt-get update && apt-get install -y --no-install-recommends \
    ffmpeg \
    curl \
    && rm -rf /var/lib/apt/lists/*

COPY --from=denoland/deno:bin /deno /usr/local/bin/deno

WORKDIR /app

COPY pyproject.toml ./
RUN pip install --no-cache-dir --upgrade pip && \
    pip install --no-cache-dir -e .

# YouTube changes often: always pull the newest yt-dlp + EJS solver.
# Bump YTDLP_CACHEBUST (or deploy with --no-cache) to force a refresh.
ARG YTDLP_CACHEBUST=1
RUN pip install --no-cache-dir -U "yt-dlp[default]" yt-dlp-ejs

COPY . .

RUN mkdir -p .cache/transcripts .cache/peaks .cache/media

EXPOSE 8080

# Use shell form to allow environment variable expansion for Render
CMD uvicorn main:app --host 0.0.0.0 --port ${PORT:-8080}