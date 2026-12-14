# University Discord bot

I built this Discord bot for my university server. The [Python bot](bot/uob.py) uses the packages listed in [requirements.txt](bot/requirements.txt).

## Run with Docker Compose

1. Copy `.env.example` to `.env` in the repository root.
2. Set `TOKEN` in your local `.env` to your Discord bot token. Keep it private.
3. Run `docker compose up --build` from the repository root.

Compose passes the token to the bot at runtime. You can also supply `TOKEN` through your shell instead of creating a file.
