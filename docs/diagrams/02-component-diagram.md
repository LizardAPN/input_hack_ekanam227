# Component Diagram

## Main Components and Dependencies

```mermaid
flowchart LR
    subgraph TelegramBot["Telegram Bot"]
        Handlers[handlers.py\nCommands & Callbacks]
        Services[services.py\nAPI Client]
        Keyboards[keyboards.py]
    end

    subgraph Backend["Backend App"]
        subgraph Controllers["Controllers"]
            UserRouter[user_handlers]
            TickerRouter[ticker_handlers]
            UserTickerRouter[user_ticker_handlers]
            AgentRouter[agent_handlers]
        end

        subgraph ServicesBackend["Services"]
            UserService[UserService]
            CompanyService[CompanyService]
            UserTickerService[UserTickerService]
            Agent[Agent]
        end

        subgraph Repos["Repositories"]
            UserRepo[UserRepository]
            CompanyRepo[CompanyRepository]
            UserTickerRepo[UserTickerRepository]
        end

        subgraph IoC["IoC (Dishka)"]
            RepoProvider[RepoProvider]
            ServiceProvider[ServiceProvider]
        end
    end

    subgraph Tasks["Backend Tasks"]
        Lenta[Lenta_parser]
        RBC[Rbc_parser]
        Agg[Agg_parser]
        DateParser[date_parser]
    end

    subgraph Analytics["Analytics"]
        Parsing[parsing/]
        Preprocess[preprocess/]
        EDA[eda/]
    end

    Handlers --> Services
    Services -->|HTTP| Controllers
    Controllers --> ServicesBackend
    ServicesBackend --> Repos
    ServicesBackend --> Agent
    RepoProvider --> Repos
    ServiceProvider --> ServicesBackend
    Agent --> Qdrant
    Agent --> OpenAI
    Repos --> SQLite
    Tasks --> SQLite
```

## API Endpoints Structure

```mermaid
flowchart TB
    subgraph API["/api/v1"]
        subgraph Users["/users"]
            POST_User[POST / - Create/Get user]
            GET_Tickers[GET /{id}/tickers - User subscriptions]
            POST_Add[POST /{id}/tickers - Add ticker]
            DEL_Remove[DELETE /{id}/tickers/{ticker} - Remove]
        end

        subgraph Tickers["/tickers"]
            GET_All[GET / - All tickers]
            POST_Create[POST / - Create ticker]
            GET_Summary[GET /{ticker}/news_summary]
        end

        subgraph Agent["/agent"]
            GET_Resonance[GET /{ticker}/most_resonance/limit/{n}]
            POST_Interpret[POST /interpretation]
            GET_Weekly[GET /weekly_summary_and_interpretation]
        end
    end

    API --> SQLite
    API --> Qdrant
    API --> OpenAI
```
