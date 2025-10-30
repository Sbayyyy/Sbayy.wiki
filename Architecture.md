flowchart TD
    subgraph UI["Presentation Layer"]
        A1[Next.js Frontend]:::ui
        A2[ASP.NET Controllers]:::ui
        A3[DTOs & Validators]:::ui
        A4[Auth Middleware (JWT/Firebase)]:::ui
    end

    subgraph APP["Application Layer"]
        B1[CartService]:::app
        B2[ListingService]:::app
        B3[User, Cart, Listing Entities]:::domain
        B4[IDataProvider / Repositories Interfaces]:::app
    end

    subgraph DB["Persistence Layer"]
        C1[EfDataProvider / DapperDataProvider]:::infra
        C2[EF Core / PostgreSQL / SQLite]:::infra
        C3[Repositories Implementations]:::infra
        C4[UnitOfWork / Transactions]:::infra
    end

    A1 --> A2
    A2 --> A3
    A3 --> B1
    A2 --> B2
    B1 --> B4
    B2 --> B4
    B4 --> C1
    C1 --> C2
    C1 --> C3

    classDef ui fill:#9be7ff,stroke:#0288d1,color:#000
    classDef app fill:#c8e6c9,stroke:#388e3c,color:#000
    classDef domain fill:#fff9c4,stroke:#fbc02d,color:#000
    classDef infra fill:#ffcdd2,stroke:#c62828,color:#000
