# Quiz Game MCP

**Mistral AI × MCP Hackathon, Paris (2025)**

A multiplayer quiz where an AI agent can play next to humans. Mistral writes the questions for any theme, and an MCP server exposes the game as tools, so an assistant such as Claude or Le Chat can join a session, answer and read the scores.

<!-- Add a screenshot of a game session here: ![Game](docs/game.png) -->

## How it works

1. **Create a session** (`backend/game_api.py`). The FastAPI service takes a theme, asks `mistral-medium` for multiple-choice questions, and stores the session and its questions in Firestore.
2. **Let an AI agent play** (`mcpserver/`). A FastMCP server exposes four tools on the same Firestore data: `add_player`, `get_next_question`, `submit_answer` and `get_scores`. Any MCP client can connect to it and play like a human player.
3. **Play in the browser** (`frontend/`). A Next.js app to create a session, join it with a code and follow the game.

## Team and my part

Built in a team at the hackathon. **My part: the game backend** (`backend/game_api.py`): session creation, question generation with Mistral, and storage in Firestore.

## Run

Requires Python 3.13 (3.11 for the game API alone) with [uv](https://docs.astral.sh/uv/), Node.js, a Mistral API key and a Firebase service account.

```bash
# Game API
cd backend
uv run game_api.py            # or: docker compose up (reads backend/.env)

# MCP server
cd mcpserver
uv run main.py                # serves MCP over HTTP on port 7860

# Frontend
cd frontend
npm install && npm run dev
```

Environment variables: `MISTRAL_API_KEY` for the game API. Both services read Firestore: on Google Cloud they use the default credentials; locally, set `GCP_DEPLOYMENT=false` and put the service account JSON in `FIREBASE_SERVICE_ACCOUNT_KEY`.

## Limits

This is a 48-hour prototype. The waiting room in the frontend refreshes by polling, and some of its data is still mocked; real-time updates over WebSockets were not built.

## Stack

Python · FastAPI · Mistral API · FastMCP · Firestore · Next.js · Docker
