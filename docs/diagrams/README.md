# System Architecture Diagrams

This directory contains architecture diagrams for the **Economics News System** — a Telegram bot for trading news summarization, sentiment analysis, and market interpretation.

## Diagrams Index

| Diagram | Description |
|---------|-------------|
| [01-system-overview.md](./01-system-overview.md) | High-level system architecture: components, layers, and data flow |
| [02-component-diagram.md](./02-component-diagram.md) | Component structure, API endpoints, and dependencies |
| [03-data-flow.md](./03-data-flow.md) | Data flows: news ingestion pipeline, user request flows, ER model |
| [04-backend-architecture.md](./04-backend-architecture.md) | Backend module structure, IoC, Agent service, Tasks pipeline |

## Viewing Diagrams

These diagrams use **Mermaid** syntax. They can be viewed:

- **GitHub/GitLab**: Rendered automatically in markdown preview
- **VS Code**: Install "Markdown Preview Mermaid Support" extension
- **Online**: [Mermaid Live Editor](https://mermaid.live/)

## System Summary

```
Users (Telegram)
    ↓
Telegram Bot (aiogram)
    ↓ HTTP
FastAPI Backend
    ├→ SQLite (users, companies, subscriptions)
    ├→ Qdrant (news embeddings, vector search)
    └→ OpenAI (summarization, interpretation)
```

### Key Features

- **Subscription management** — Users subscribe to news by ticker (GAZP, LKOH, etc.)
- **Ticker analytics** — Summary, sentiment, top resonant news, LLM interpretation
- **Weekly summary** — Market overview with interpretation
- **News pipeline** — Parsers (Lenta, RBC) → Scoring → Qdrant vector store
