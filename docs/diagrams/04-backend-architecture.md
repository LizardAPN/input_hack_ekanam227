# Backend Architecture

## Backend Module Structure

```mermaid
flowchart TB
    subgraph Backend["backend/app"]
        main[main.py\nFastAPI App]
        config[config.py]

        subgraph Controllers["controllers/"]
            router[__init__\nAPIRouter /api]
            v1[v1/\nAPIRouter /v1]
            user_h[user_handlers\n/users]
            ticker_h[ticker_handlers\n/tickers]
            user_ticker_h[user_ticker_handlers\n/users/.../tickers]
            agent_h[agent_handlers\n/agent]
        end

        subgraph Service["service/"]
            UserService[user.py]
            CompanyService[company.py]
            UserTickerService[user_ticker.py]
            Agent[agent.py]
            Schemas[schemas.py]
        end

        subgraph Repos["repos/"]
            UserRepo[user.py]
            CompanyRepo[company.py]
            UserTickerRepo[user_ticker.py]
        end

        subgraph Database["database/"]
            Models[models.py\nUserModel, CompanyModel,\nUserTickerAssociation]
            SQLite[sqlite.py]
            Postgres[postgres.py]
            Qdrant[qdrant.py]
        end

        subgraph IoC["ioc/"]
            RepoProvider[repo_ioc.py\nSQLite, Qdrant, OpenAI]
            ServiceProvider[service_ioc.py]
        end
    end

    main --> config
    main --> router
    main --> IoC
    router --> v1
    v1 --> user_h
    v1 --> ticker_h
    v1 --> user_ticker_h
    v1 --> agent_h
    user_h --> UserService
    ticker_h --> CompanyService
    ticker_h --> Agent
    user_ticker_h --> UserTickerService
    agent_h --> Agent
    UserService --> UserRepo
    CompanyService --> CompanyRepo
    UserTickerService --> UserTickerRepo
    Agent --> Qdrant
    Agent --> OpenAI
    Repos --> Models
    Repos --> SQLite
```

## Dependency Injection (Dishka)

```mermaid
flowchart TB
    subgraph Request["Per-Request Scope"]
        UserService
        CompanyService
        UserTickerService
        Agent
    end

    subgraph App["App Scope"]
        SQLiteSession[SQLiteAsyncSession]
        QdrantClient[AsyncQdrantClient]
        OpenAIClient[OpenAI]
        UserRepo
        CompanyRepo
        UserTickerRepo
    end

    UserService --> UserRepo
    CompanyService --> CompanyRepo
    UserTickerService --> UserTickerRepo
    UserTickerService --> UserRepo
    UserTickerService --> CompanyRepo
    Agent --> QdrantClient
    Agent --> OpenAIClient
    UserRepo --> SQLiteSession
    CompanyRepo --> SQLiteSession
    UserTickerRepo --> SQLiteSession
```

## Agent Service Internal Flow

```mermaid
flowchart TB
    subgraph AgentMethods["Agent Methods"]
        get_summary[get_summary_by_ticker]
        get_resonance[get_ticker_most_resonance]
        get_interpret[get_an_interpretation]
        get_weekly[get_weekly_summary_and_interpretation]
    end

    subgraph QdrantOps["Qdrant Operations"]
        Scroll1[scroll input_hak\nlimit 100]
        Scroll2[scroll input_hak\norder_by probability]
        Scroll3[scroll input_hak\nlimit 10]
    end

    subgraph LLMOps["LLM Operations"]
        GPT4Mini[GPT-4.1-mini\nSummarization]
        DeepSeek[DeepSeek-R1\nInterpretation]
        GPT4Turbo[GPT-4-turbo\nWeekly overview]
    end

    get_summary --> Scroll1
    Scroll1 --> GPT4Mini
    get_summary --> |"summary_text/title"| Context1[Context builder]

    get_resonance --> Scroll2
    Scroll2 --> |"title, sentiment, probability, source, url"| Resonances[Resonance list]

    get_interpret --> DeepSeek
    get_interpret --> |"summary + resonance"| Prompt[Structured prompt\nthink: ...\nanswer: ...]

    get_weekly --> Scroll3
    Scroll3 --> GPT4Turbo
    GPT4Turbo --> get_interpret
```

## Backend Tasks (News Pipeline)

```mermaid
flowchart LR
    subgraph Tasks["backend/tasks/"]
        main[main.py\nOrchestrator]
        Lenta[Lenta_parser.py]
        RBC[Rbc_parser.py]
        Agg[Agg_parser.py]
        Date[date_parser.py]
        Scoring[scoring_model.py]
    end

    subgraph Models["ML Models"]
        CHMF[catboost_CHMF.pkl]
        GAZP[catboost_GAZP.pkl]
        LKOH[catboost_LKOH.pkl]
        T[catboost_T.pkl]
    end

    Lenta --> main
    RBC --> main
    Agg --> main
    main --> Date
    main --> Scoring
    Scoring --> Models
```
