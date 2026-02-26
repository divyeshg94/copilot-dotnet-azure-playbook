# Demo Application — API Specifications

This document defines **enforceable, AI-friendly** API rules for the Demo backend.
It favors **decision rules** over blanket “always” statements.

> Apply rigor proportional to the scope of the change:
> - Small fixes: avoid unrelated scaffolding.
> - Feature/system changes: include boundary validation, security, and tests that meaningfully cover the change.

---

## 1) Core principles

- **Secure by default**: endpoints are authenticated and authorized with claims unless explicitly public.
- **Consistency**: follow existing patterns in the codebase (routing, DTOs, error shape).
- **Boundary validation**: validate *external* inputs at system boundaries; avoid duplicated validation across layers unless required for correctness/safety.
- **Clean architecture**: controllers orchestrate; business logic lives outside the web layer; EF/Core models stay in the data layer.

---

## 2) Endpoint design

### Resource naming
- Prefer **resource nouns** and **plural** routes: `/api/v1/trainings`, `/api/v1/users/{id}`.
- Use nested routes only when it clarifies ownership: `/api/v1/users/{id}/trainings`.

### HTTP methods
- `GET` — read (no side effects)
- `POST` — create or server-side action
- `PUT` — full replace (idempotent)
- `PATCH` — partial update (idempotent where feasible)
- `DELETE` — delete (idempotent)

### Idempotency
- For actions that may be retried (UI retries, network failures), design to be **idempotent** where practical.
- If true idempotency is not feasible, document retry behavior and return deterministic errors (e.g., `409 Conflict`).

---

## 3) Authentication & authorization

### Defaults
- **Default to `[Authorize]`**.
- **External Application endpoints** - For endpoints accessed from other applications use **[ServiceFilter(typeof(CustomAuthorization))]**

### Authorization style
- Prefer **policy-based** authorization (claims) and keep authorization decisions close to the boundary (controller/service entry point).
- Do not leak framework-specific auth types into business logic (pass simple primitives/claims where needed).

---

## 4) Input validation

### Decision rule
Validate external inputs at **system boundaries** (controller/minimal API layer).
Do **not** duplicate the same validations in multiple layers unless required for safety.

### Guidance
- Use approved validation approaches (e.g., FluentValidation) where present.
- Prefer **clear, actionable** validation errors over exhaustive rule sets.
- Business layer may enforce **domain invariants** (e.g., “end date must be >= start date”) even if boundary validation exists.

---

## 5) Errors & response shape

### Prefer ProblemDetails
Use `ProblemDetails` / `ValidationProblemDetails` for error responses when possible (standard tooling + Swagger support).

Return codes:
- `400` invalid input (validation)
- `401` unauthenticated
- `403` authenticated but not permitted
- `404` not found (avoid leaking sensitive existence information if applicable)
- `409` conflict (optimistic concurrency, duplicates)
- `429` rate limited
- `500` unexpected server error (with safe message)

### Exception handling
- Convert exceptions into safe, consistent responses.
- Do not expose stack traces or internal identifiers to clients.

---

## 6) Pagination, filtering, sorting

### Lists
- For list endpoints, support pagination (**PagedEntities** helper DTO).
- Avoid expensive `totalCount` by default on large datasets; include it only when it’s cheap or required by UX.

### Filters
- Validate filter/sort fields against an allowlist to prevent “field injection”.
- Default sort should be deterministic (stable results between pages).

---

## 7) Logging & observability

Logging should support **diagnosis and auditability**.

Log:
- Failures and unexpected conditions
- Key state transitions (create/approve/disable)
- Correlation identifiers (request id, user id *if not sensitive*)

Do not log:
- Tokens, secrets, decrypted values, NHS numbers, or other sensitive identifiers
- Repetitive success paths without diagnostic value

---

## 8) Sensitive data handling

Treat authentication data, user identifiers, and tokens as **sensitive by default**.

Rules:
- Do not log sensitive or decrypted values
- Handle decryption failures **safely and explicitly**
- Do not assume decrypted data is valid

If sensitive-data requirements are unclear, pause and ask for clarification rather than guessing.

---

## 9) Versioning & compatibility

- Version APIs in the URL (e.g., `/api/v1/...`) unless the codebase uses an alternative.
- Breaking changes require a version bump or an explicit compatibility strategy.

---

## 10) Documentation & examples

- Keep Swagger/OpenAPI accurate for new or changed endpoints.
- Document auth requirements, error codes, and pagination parameters.
- Include at least one request/response example for new endpoints.

### Example (illustrative)
```http
GET /api/v1/trainings?page=1&Take=20
Authorization: Bearer <token>
```

Success:
```json
{
  "entities": [],
  "count": 1,
}
```