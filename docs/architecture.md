# Demo Application — Architecture Guide

This document summarizes the **enforceable architectural rules** for the Demo application.

---

## 1) Overview

- **Backend**: .NET 8 Web API
- **Frontend**: Angular 19
- **Style**: Layered / Clean Architecture (dependencies point inward)

Primary goal: keep **business logic independent** of web and data frameworks.

---

## 2) Clean Architecture boundaries

### Layer responsibilities

**Web / Presentation (e.g., `Demo.Web`)**
- HTTP endpoints, authentication/authorization, request/response mapping
- Validates *external* inputs (model binding / boundary validators)
- Calls application/business services
- **No** business rules beyond orchestration

**Business / Application (e.g., `Demo.Business`)**
- Use cases, domain rules, workflows
- Interfaces (ports) for data access and external services
- Keeps framework-specific types out of core logic

**Data / Infrastructure (e.g., `Demo.SQL`)**
- EF Core, repositories, migrations, external integrations
- Implements interfaces defined inward (business/application)
- Code first migration approach to be used `Add-Migration` and `Update-Database` on `DbContext`
- Use `RepositoryModel` to query EF entities; map to/from business models

### Not allowed (actively enforced)
- Controllers accessing repositories `IRepository<T>` or `DbContext` directly
- Business logic depending on web or framework-specific types
- Data access models (EF entities) exposed outside the data layer

If a request appears to require violating these boundaries:
1) explain the conflict,
2) propose a compliant alternative,
3) only proceed with boundary breaks if the user explicitly confirms.

---

## 3) Project structure (conceptual)
```
src/
+-- CopilotPlaybook.Api/
¦   +-- Controllers/        # API controllers — thin, delegate to services
¦   +-- Services/           # Business logic — testable, no HTTP concerns
¦   +-- Models/             # Domain models, DTOs, Result<T>
¦   +-- Validators/         # FluentValidation validators
+-- CopilotPlaybook.Infrastructure/
¦   +-- Messaging/          # Service Bus publisher + processor
¦   +-- Storage/            # Blob storage client wrappers
¦   +-- Data/               # DbContext, repositories, migrations
+-- CopilotPlaybook.Tests/
    +-- Unit/               # xUnit unit tests
    +-- Integration/        # TestContainers integration tests
```

Guidelines:
- DTOs for API contracts should not be EF entities.
- Interfaces live “inward”; implementations live “outward”.

---

## 4) Change workflow (how to add/modify a feature)

> Apply rigor proportional to scope.

### When adding a new feature
1. Define the **use case** in the business/application layer (inputs/outputs).
2. Add or extend **interfaces** needed for persistence or integrations.
3. Implement the data/integration details in the infrastructure layer.
4. Add the API endpoint (controller) as orchestration + mapping only.
5. Add tests:
   - Unit tests for business rules
   - Integration tests for data/API where the change touches boundaries

### When modifying existing behavior
- Prefer the **smallest safe change**.
- Preserve backward compatibility unless a breaking change is intentional and versioned.
- Update documentation only when behavior changes (avoid “paper updates”).

---

## 5) Validation & security responsibilities
- Validate **external inputs at boundaries** (web layer).
- Do not duplicate validation across layers unless required for safety/correctness.
- Calculated inputs at service layer needs to be validated
- Treat identifiers/tokens and regulated data as sensitive by default:
  - do not log decrypted values
  - handle decryption failures explicitly
  - do not assume decrypted data is valid

---

## 6) Performance decisions (decision rules)

- Use async I/O for database and network calls.
- Prefer query optimizations and indexing before major refactors.
- Consider stored procedures only when a query is:
  - high frequency,
  - large in data volume,
  - a proven bottleneck (measured).
  Do not convert by default. If proposing a stored procedure, explain why and ask for confirmation.

- Cache only when it’s justified by access patterns and invalidation is clear.
- Suggest a Cache Invalidation strategy by default once confirmed implement

---

## 7) Testing pyramid

- **Unit**: business rules (fast, deterministic) using NUnit, Create if not exists and Modify if already exists
- **Integration**: API + data boundaries (real wiring, minimal mocks) using NUnit
- **E2E/UI**: All user flows (optimize for stability)

---

## 8) Cross-cutting concerns

- **Logging**: failures + key state transitions; avoid noisy success logs
- **Observability**: correlation ids, meaningful metrics
- **Dependency policy**: do not add new dependencies unless existing libraries are insufficient; justify impact
