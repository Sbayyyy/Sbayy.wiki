# SBay Coding Guidelines
**Version:** 1.0  
**Last Updated:** October 2025  

These conventions keep our code consistent, safe, and easy to change.  
When in doubt: **prefer clarity over cleverness**.

---

## 1. Language & Tooling
- **Backend:** .NET 8, C# 12, Nullable enabled, `LangVersion=latest`.  
- **Frontend:** Next.js (App Router), TypeScript strict mode, ESLint + Prettier.  
- **Formatting:** `dotnet format` / Prettier on commit.  
- **Analyzers:** Enable `Microsoft.CodeAnalysis.NetAnalyzers` and `StyleCop.Analyzers`. Treat warnings as errors in CI.

```xml
<!-- Directory.Build.props -->
<Project>
  <PropertyGroup>
    <Nullable>enable</Nullable>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
    <AnalysisMode>AllEnabledByDefault</AnalysisMode>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Microsoft.CodeAnalysis.NetAnalyzers" Version="8.*" PrivateAssets="all"/>
    <PackageReference Include="StyleCop.Analyzers" Version="1.*" PrivateAssets="all"/>
  </ItemGroup>
</Project>
```
## 2. Solution & Folder Structure
/src
  /SBay.Domain           // Entities, Value Objects, Enums, Domain events (no EF)
  /SBay.Application      // Use cases, ports (interfaces), DTOs, validators
  /SBay.Infrastructure   // EF/Dapper/Mongo adapters, DataProvider, migrations
  /SBay.Web              // ASP.NET API (Presentation), controllers, middleware
  /SBay.Frontend         // Next.js app (optional repo if separate)
/tests
  /SBay.UnitTests
  /SBay.IntegrationTests
/docs

##3. Naming & Style (C#)
- Files & Types: PascalCase (CartService.cs, UserRepository.cs).

- Members: PascalCase for public, camelCase for private fields, prefix private readonly fields with _.

- Interfaces: Prefix with I (IDataProvider, IUnitOfWork).

- Async: Suffix methods with Async (GetByIdAsync); no async void (except event handlers).

- Constants: PascalCase.

- Generics: T, TItem, TKey, etc.

## 4. SOLID & Layring
Single Responsibility: One reason to change per class.

Dependency Inversion: Application depends on ports (interfaces), not concrete infra.

No domain leakage: Presentation never directly touches DbContext or provider internals.

No business logic in controllers: Controllers delegate to application services.

Domain first: Business rules live in Domain or Application, not Infrastructure

## 5. Exceptions, Errors & Logging
Don’t swallow exceptions — handle or bubble up.

Use ASP.NET ProblemDetails for error responses.

Logging: Use ILogger<T>. Log contextually; avoid PII. Use structured logs:
```csharp
_log.LogWarning("Listing {ListingId} not found for seller {SellerId}", listingId, sellerId);
```

No Console.WriteLine in production code.

## 6. Git
. Git, Branching & Commits

- Branches: feature/<short-name>, fix/<short-name>.

- Conventional Commits:

- feat: add feature

- fix: bug fix

- docs: documentation

- refactor: internal change

- test: new tests

