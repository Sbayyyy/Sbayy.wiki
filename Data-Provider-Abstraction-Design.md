# Data Provider Abstraction Design  
**Project:** SBay – Regional Marketplace Platform  
**Version:** 1.0  
**Author:** Mohamad Arabi  
**Last Updated:** October 2025  

---

## 1. Purpose
The SBay backend is designed to be **database-agnostic**.  
Instead of directly depending on Entity Framework or a specific database, all data access is abstracted through a **Data Provider** interface (`IDataProvider`).

This enables:
- Swapping database technologies (PostgreSQL, MongoDB, SQLite, etc.) without changing business logic.  
- Easier testing via mock or in-memory providers.  
- Consistent validation and transaction control across providers.  

---

## 2. Design Goals
| Goal | Description |
|------|--------------|
| **Agnostic Architecture** | Business and application layers never reference ORM-specific code. |
| **Consistency** | All providers follow the same interfaces and naming conventions. |
| **Safety** | Providers must validate data and enforce transaction boundaries. |
| **Testability** | The system can run against in-memory or stub providers for automated testing. |
| **Extensibility** | New providers (EF Core, Dapper, Mongo, etc.) can be added easily. |

---

## 3. Architectural Overview

```mermaid
flowchart LR
    APP["Application Layer<br>(Services & Use Cases)"]
    DP[["IDataProvider<br>Abstraction Layer"]]
    REPOS["Repositories Interfaces<br>(IUserRepository, IListingRepository, ICartRepository, etc.)"]
    IMPL["Concrete Providers<br>(EF Core / Dapper / Mongo / InMemory)"]
    DB["Database<br>(PostgreSQL, MongoDB, etc.)"]

    APP --> DP
    DP --> REPOS
    REPOS --> IMPL
    IMPL --> DB
