# System Architecture Overview

Economics News System — Telegram bot for trading news summarization, sentiment analysis, and market interpretation.

## High-Level Architecture

```mermaid
flowchart TB
    subgraph Users["👤 Users"]
        Telegram[Telegram Client]
    end

    subgraph Client["Client Layer"]
        Bot[Telegram Bot\naiogram]
    end

    subgraph Backend["Backend Layer"]
        API[FastAPI REST API\n/api/v1]
    end

    subgraph Services["Service Layer"]
        UserSvc[User Service]
        CompanySvc[Company Service]
        TickerSvc[User-Ticker Service]
        AgentSvc[Agent Service]
    end

    subgraph Data["Data Layer"]
        SQLite[(SQLite\nUsers, Companies,\nUser-Ticker Subscriptions)]
        Qdrant[(Qdrant Vector DB\nNews Embeddings\ninput_hak collection)]
        OpenAI[OpenAI LLM\nGPT-4 / DeepSeek]
    end

    subgraph ETL["Data Pipeline"]
        Parsers[News Parsers\nLenta, RBC, Agg]
        Tasks[Tasks Module\nScoring, Parsing]
    end

    Telegram <-->|Polling| Bot
    Bot <-->|HTTP| API
    API --> UserSvc --> SQLite
    API --> CompanySvc --> SQLite
    API --> TickerSvc --> SQLite
    API --> AgentSvc --> Qdrant
    API --> AgentSvc --> OpenAI
    Parsers --> Qdrant
    Tasks --> SQLite
```

## Key Components

| Component | Technology | Purpose |
|-----------|------------|---------|
| **Telegram Bot** | aiogram 3.x | User interface, commands (/start, /broadcast, /ticker, /summary) |
| **Backend API** | FastAPI, Dishka IoC | REST API for users, tickers, subscriptions, agent features |
| **SQLite** | SQLAlchemy | Users, companies, user-ticker subscriptions |
| **Qdrant** | Vector DB | News embeddings, semantic search, relevance by ticker |
| **OpenAI** | GPT-4, DeepSeek | Summarization, sentiment interpretation, reasoning |
| **MOEX API** | apimoex | Stock price data for charts |
| **Parsers** | Lenta, RBC, Agg | News ingestion pipeline |
