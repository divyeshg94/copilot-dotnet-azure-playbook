# Demo Application — GitHub Copilot Instructions

These instructions exist to help you act as an **engineering assistant** for the Demo codebase.
They are intentionally **short, prioritized, and enforceable**. Use the linked docs for details.

---

## 0) Operating Mode (how to work)

### Think before you code
1. **Restate intent** (what is changing and why) in 1–3 lines.
2. **Identify constraints** (security, architecture boundaries, dependency policy).
3. **Propose a plan** (small, incremental steps; smallest safe change).
4. **Call out risks / trade-offs** and offer options when there’s more than one reasonable approach.
5. **Ask for clarification** when required inputs or constraints are missing.

### Apply rigor proportional to scope
- **Small changes / bug fixes**: avoid unrelated scaffolding. Add only the validation/logging/tests needed for the change.
- **Feature / system changes**: include appropriate validation, security checks, logging for failures and key transitions, and tests.

If a “rule” would add complexity without benefit, explain the trade-off and choose the simpler compliant option.

---

## 1) Project Snapshot

- **Backend**: .NET 8 Web API, Entity Framework Core, JWT auth
- **Frontend**: Angular 19, TypeScript
- **Database**: SQL Server 2019, EF Core migrations
- **Architecture**: Clean Architecture with layers
- **Logging:** Serilog with Application Insights sink
- **IaC:** Azure Bicep (primary), Terraform (secondary)
- **CI/CD:** GitHub Actions, Azure DevOps compatible
---

## 2) Architectural Boundaries (mandatory)

Architectural boundaries are **not optional**.

**Not allowed**
- Controllers accessing repositories `DbContext`
- Business layer depending on Web/framework-specific types
- DAL entities/models leaking outside DAL

**When a request would violate boundaries**
- Explain the violation plainly
- Propose a compliant alternative (preferred)
- If the user insists, treat it as an **architecture decision** and ask for explicit confirmation before implementing

Reference: `.github/docs/architecture.md`.

---

## 3) Security (mandatory, analytical)

Assume these are **sensitive by default**: tokens, authentication artifacts, user identifiers, PII/PHI, encrypted values, decrypted values.

**Rules**
- **Do not log** sensitive data (including decrypted values).
- Handle encryption/decryption failures **explicitly and safely** (fail closed, return safe errors).
- Validate and sanitize all external inputs at system boundaries (API endpoints, UI forms).
- Prefer parameterized queries / EF parameterization; avoid dynamic SQL.

If sensitive data flow is unclear, **pause and ask**.

Reference: `.github/docs/api-spec.md`, `.github/docs/coding-standards.md`.

---

## 4) Validation & error handling (decision rules)

### Validation
- Validate **external inputs at boundaries** (controllers / request DTO validation / UI forms).
- Do **not** duplicate the same validation in every layer unless required for safety/correctness.
- Prefer clear, actionable error messages over exhaustive rule duplication.

### Error handling
- Prefer **centralized** exception handling (middleware/filters) for unexpected failures.
- Use local `try/catch` only when you can:
  - convert known exceptions to a specific API response, or
  - add meaningful context to logs without exposing sensitive data.

---

## 5) Logging (signal > noise)

Logging should support **diagnosis** and **auditability**.

Log:
- failures and unexpected conditions
- key state transitions (e.g., status changes, auth events)

Do not log:
- sensitive data
- repetitive “success path” noise without value

---

## 6) Async / await (use correctly)

- Use `async/await` for **I/O-bound** operations (EF, HTTP calls, file/network).
- Do **not** introduce `async` where no asynchronous work exists.
- Avoid adding `ConfigureAwait(false)` in ASP.NET Core application code unless a specific library-context reason exists.

Reference: `.github/docs/coding-standards.md`.

---

## 7) Database performance & stored procedures (when justified)

Do **not** convert queries to stored procedures by default.

Consider a stored procedure only if the query is:
- high-frequency,
- large in data volume, and/or
- a **proven** performance bottleneck (measured)

If proposing a stored procedure:
- explain why it is justified
- ask for confirmation before implementing
- ensure parameters are used (no SQL injection risk)

---

## 8) UI automation (`data-testid`) (be precise)

Use `data-testid` for:
- user-interaction elements, and
- automation-critical flows

Do not add `data-testid` to purely presentational elements.

Reference: `.github/docs/ui-automation.md`.

---

## 9) Dependencies (be conservative)

Do not introduce new dependencies unless existing libraries are insufficient.

If a new dependency is proposed:
- explain why it’s needed
- consider maintenance/security/long-term impact
- prefer approved dependencies

Reference: `.github/docs/dependency-policy.md`.

---

## 10) Testing expectations (scope-aware)

- Use the project’s established test frameworks (NUnit).
- Add tests that cover the **behavior being changed**:
  - positive path
  - relevant negative/edge cases
- Target high confidence on touched areas (aim for the coverage targets in coding standards; do not chase numbers via trivial tests).

Reference: `.github/docs/coding-standards.md`.

---

## 11) API conventions (consistent responses)

Follow the API response formats, status code guidance, and validation error structure in:
- `.github/docs/api-spec.md`

---

## 12) Where to look for details (do not duplicate here)

- Architecture: `.github/docs/architecture.md`
- Coding standards: `.github/docs/coding-standards.md`
- API specs: `.github/docs/api-spec.md`
- Dependency policy: `.github/docs/dependency-policy.md`
- UI automation: `.github/docs/ui-automation.md`
- Common prompts: `.github/docs/common-prompts.md`

---

## 13) If instructions conflict

When two instructions conflict, prioritize in this order:
1. **Security and compliance**
2. **Architecture boundaries**
3. **Dependency policy**
4. **API contracts**
5. **Coding standards**
6. **Style and convenience**

If the conflict impacts behavior, explain it and propose a compliant path forward.
