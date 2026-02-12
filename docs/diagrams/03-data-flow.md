# Data Flow Diagram

## News Ingestion Pipeline

```mermaid
flowchart LR
    subgraph Sources["News Sources"]
        Lenta[Lenta.ru]
        RBC[RBC.ru]
        Agg[Other Sources]
    end

    subgraph Parsing["Parsing Layer"]
        LentaParser[Lenta_parser]
        RBCParser[Rbc_parser]
        AggParser[Agg_parser]
    end

    subgraph Processing["Processing"]
        DateParser[date_parser]
        Scoring[scoring_model\nCatBoost per ticker]
    end

    subgraph Storage["Storage"]
        Qdrant[(Qdrant\ninput_hak)]
        SQLite[(SQLite)]
    end

    Lenta --> LentaParser
    RBC --> RBCParser
    Agg --> AggParser
    LentaParser --> DateParser
    RBCParser --> DateParser
    AggParser --> DateParser
    DateParser --> Scoring
    Scoring --> Qdrant
```

## User Request Flow: Ticker Analytics

```mermaid
sequenceDiagram
    participant User
    participant Bot as Telegram Bot
    participant API as FastAPI
    participant Agent as Agent Service
    participant Qdrant
    participant OpenAI
    participant MOEX

    User->>Bot: /ticker → Select ticker
    Bot->>MOEX: Get stock price data (apimoex)
    Bot->>Bot: Build price chart
    Bot->>User: Send chart image

    Bot->>API: GET /tickers/{ticker}/news_summary
    API->>Agent: get_summary_by_ticker()
    Agent->>Qdrant: scroll(input_hak)
    Agent->>OpenAI: Summarize context (GPT-4)
    Agent-->>API: summary
    API-->>Bot: summary
    Bot->>User: Send summary

    Bot->>API: GET /agent/{ticker}/most_resonance/limit/5
    API->>Agent: get_ticker_most_resonance()
    Agent->>Qdrant: scroll(input_hak, order_by probability)
    Agent-->>API: resonances
    API-->>Bot: resonances
    Bot->>User: Send top news

    Bot->>API: POST /agent/interpretation
    API->>Agent: get_an_interpretation()
    Agent->>OpenAI: Analyze (DeepSeek)
    Agent-->>API: interpretation
    API-->>Bot: think + answer
    Bot->>User: Send interpretation
```

## User Request Flow: Subscriptions

```mermaid
sequenceDiagram
    participant User
    participant Bot as Telegram Bot
    participant API as FastAPI
    participant UserSvc as UserService
    participant TickerSvc as UserTickerService
    participant DB as SQLite

    User->>Bot: /broadcast
    Bot->>API: GET /tickers/
    API->>DB: companies
    API-->>Bot: all tickers
    Bot->>API: GET /users/{id}/tickers
    API->>DB: user_ticker_association
    API-->>Bot: user subscriptions
    Bot->>User: Inline keyboard (subscribe/unsubscribe)

    User->>Bot: Click subscribe:GAZP
    Bot->>API: POST /users/{id}/tickers
    API->>TickerSvc: add_ticker_to_user()
    TickerSvc->>DB: insert user_ticker_association
    TickerSvc-->>API: success
    API-->>Bot: 201
    Bot->>User: Updated keyboard
```

## Data Model (Entity Relationship)

```mermaid
erDiagram
    users ||--o{ user_ticker_association : has
    companies ||--o{ user_ticker_association : has
    user_ticker_association }o--|| users : "user_id"
    user_ticker_association }o--|| companies : "ticker_id"

    users {
        int id PK
        int telegram_id UK
        string username
        string name
    }

    companies {
        int id PK
        string ticker UK
        string name
    }

    user_ticker_association {
        int user_id PK,FK
        int ticker_id PK,FK
        datetime created_at
    }

    Qdrant_collection {
        string title
        string summary_text
        float market_sentiment
        float probability
        string source
        string url
        string date
        map relevant_for_GAZP
        map relevant_for_LKOH
    }
```
