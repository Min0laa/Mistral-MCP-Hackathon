# Quiz Game MCP (Mistral AI Hackathon)

A multiplayer quiz platform powered by Mistral AI and integrating the Model Context Protocol (MCP). This project demonstrates how AI can generate contextual game content in real-time.

## ✨ Highlights

- **AI Generation**: Mistral AI generates questions on the fly based on selected themes.
- **MCP Integration**: AI assistants can interact directly with the game (add users, fetch questions) via MCP.
- **Real-time**: Multiplayer experience with live scoring.

## 🏗 Architecture

- **Frontend**: Next.js (React)
- **Backend**: FastAPI (Python)
- **MCP Server**: FastMCP implementation

## 🚀 Setup

See the `docker-compose.yml` for a quick start, or run services individually.

```bash
# Backend
cd backend && uv run game_api.py

# Frontend
cd frontend && npm run dev
```
