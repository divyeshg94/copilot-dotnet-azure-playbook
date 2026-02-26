# Demo Application Coding Standards

These standards are a **reference for humans and AI tools**.

## How to apply these standards

**Apply rigor proportional to the scope of the change:**
- **Small changes / bug fixes**: keep the change focused; do not introduce unrelated scaffolding (new layers, new abstractions, broad refactors) unless required to fix the issue.
- **Feature or system changes**: address validation, security, testability, and observability for the new or changed behavior.
- If a guideline would increase complexity without clear benefit, **explain the trade-off** and propose a simpler compliant option.

## C# Backend

### Naming
- **Types / Methods / Properties**: `PascalCase`
- **Parameters / locals**: `camelCase`
- **Private fields**: `camelCase`
- **Interfaces**: `IThing`
- **Async methods**: suffix with `Async`

### File and type layout (preferred)
1. `using` directives
2. `namespace`
3. Type declaration
4. Fields → Constructor → Public members → Private helpers

Keep files **single-responsibility** (one primary type per file unless there is a strong reason).

### Async and I/O
Use `async/await` for **I/O-bound** work (DB, HTTP, filesystem).
- Prefer `Task`/`Task<T>` and propagate async all the way up.
- Avoid `Task.Result` / `.Wait()` (deadlock risk).
- Do not introduce async where there is **no asynchronous work**.
- Support cancellation for long-running or user-triggered operations (e.g., `CancellationToken`).

### Exceptions and error handling
- Use exceptions for **exceptional** conditions, not control flow.
- Catch only when you can:
  - Add actionable context, or
  - Translate to a user-safe response, or
  - Implement a recovery/fallback.
- Prefer specific exception types over `catch (Exception)`; if you must catch-all at a boundary, **rethrow or wrap** with context.

### Validation
Validate **external inputs at system boundaries** (controller endpoints, message handlers, job entrypoints).
- Avoid duplicating the same validation across layers unless required for safety/correctness.
- Prefer clear error messages over exhaustive rule lists.

### Logging (diagnosis + auditability)
Log:
- Failures and unexpected conditions
- Key state transitions (created/updated/approved, external call started/finished, job checkpoint, exceptions, etc.)

Do **not** log:
- Secrets, tokens, authentication data, decrypted values, or sensitive identifiers
- Repetitive “success” logs that do not help diagnose issues

### Data access and performance
- Keep query logic in the data layer; do not leak EF entities beyond the data boundary.
- Prefer set-based operations and server-side filtering.
- Use `AsNoTracking()` for read-only queries.
- Watch for N+1 query patterns.
- Use `PaginationExtensions` to filter and sort database queries safely.

### Security and sensitive data
Treat authentication data, user identifiers, and tokens as **sensitive by default**.
- Never log sensitive or decrypted values.
- Handle encryption/decryption failures safely and explicitly (fail closed; surface safe errors).
- Do not assume decrypted data is valid—validate before use.

### Tests
Choose the smallest test that proves the behavior:
- **Bug fix**: add a focused unit test if not exists and modify if already exists.
- **Feature**: include unit tests for business rules + integration tests for persistence/IO boundaries when the risk is non-trivial.
- Avoid brittle tests tied to implementation details (private methods, internal structure).

---

## TypeScript / Angular Frontend

### Naming
- Components: `thing.component.ts`, class `ThingComponent`
- Services: `thing.service.ts`, class `ThingService`
- Observables: suffix with `$` (e.g., `user$`)

### Components and state
- Keep templates simple; move complex logic to the component/service layer.
- Prefer immutable updates for state objects/arrays when practical.

### RxJS and subscriptions
- Prefer the `async` pipe where possible.
- If you subscribe manually, ensure teardown (e.g., `takeUntil`, `DestroyRef`, or equivalent project pattern).
- Avoid nested subscriptions; use operators (`switchMap`, `combineLatest`, etc.).

### UI test selectors (data-testid)
Use `data-testid` for elements involved in **user interaction or automation-critical flows**.
- Do not add `data-testid` to purely presentational elements.

### Client-side validation and error handling
- Validate at the UI boundary for user experience, but **do not rely on UI validation** for correctness (server validates).
- Centralize HTTP error handling in interceptors where appropriate.

### Frontend tests
- Keep unit tests focused on component/service behavior.
- Add integration/e2e coverage for critical user journeys; prefer stable selectors and deterministic waits.

---

## When a request conflicts with these standards
If implementing a request would violate an architectural boundary, add risky complexity, or introduce unsafe handling:
1. Explain the constraint and why it matters.
2. Propose a compliant alternative.
3. If needed, ask for clarification before implementing.
