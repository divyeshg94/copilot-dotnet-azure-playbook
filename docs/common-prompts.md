# Demo Application — Copilot Prompt Library (Reasoning-Driven)

These prompts are designed to get **better outcomes with fewer tokens** by:
- encouraging planning + trade-offs,
- enforcing architecture/security boundaries,
- avoiding boilerplate for small changes.

---

## 1) Implement / modify an API endpoint (recommended)
**Prompt**
> You are working in the Demo codebase (Clean Architecture: Web → Business → DAL).  
> Goal: Implement/modify endpoint **[METHOD] [ROUTE]** for **[use case]**.  
> Constraints: Do not violate architecture boundaries (controllers must not access repositories/DbContext). Treat tokens/PII as sensitive and never log them.  
> Before coding:  
> 1) restate intent,  
> 2) list assumptions + missing details you need,  
> 3) propose 2 options if there are meaningful trade-offs,  
> 4) choose the safest default.  
> Then: implement the minimal change across layers (DTO → service → repo if needed → controller), and add tests that cover the changed behavior (positive + relevant negative).

---

## 2) Create a new service (Business layer)
**Prompt**
> Create **I[ServiceName]** and **[ServiceName]Service** in Demo.Business for **[business capability]**.  
> Enforce: no web/framework types in Business. Validate external inputs at boundaries; avoid duplicated validation in every layer unless needed.  
> Provide:  
> - interface + implementation  
> - clear error model/behavior  
> - tests focused on business rules and edge cases  
> - notes on risks/trade-offs (if any)

---

## 3) Add/adjust validation
**Prompt**
> Add validation for **[request/DTO]**.  
> Validate at system boundaries (controller/UI). Do not duplicate validation across layers unless required for safety/correctness.  
> Provide clear error messages and map them to API error responses per the API spec.  
> Include tests for invalid inputs and boundary values.

---

## 4) Performance investigation and fix
**Prompt**
> Analyze this code path for performance issues (DB queries, N+1, memory, async usage).  
> Before changes: explain likely bottlenecks and how you would measure/verify.  
> Implement the smallest improvement first.  
> Only propose stored procedures if the query is more performant in SQL rather than Entity Framework; explain why and ask for confirmation before implementing.

---

## 5) Security review (analytical)
**Prompt**
> Perform a security review of this change.  
> Identify sensitive data flows (tokens, identifiers, PII/PHI).  
> Check for: authz gaps, input validation, injection risks, unsafe logging, encryption/decryption failure handling, and data exposure across layers.  
> Output: findings + severity + recommended fixes. Ask questions if anything is unclear.

---

## 6) Angular component (UI + testing)
**Prompt**
> Create/modify Angular component **[ComponentName]** for **[feature]**.  
> Use reactive forms and RxJS patterns (unsubscribe via takeUntil).  
> Add `data-testid` only for interactive/automation-critical elements.  
> Include unit tests for key behaviors and error cases.  
> Before coding: restate intent + list assumptions; propose approach if there are trade-offs.

---

## 7) Add logging (signal, not noise)
**Prompt**
> Add logging to support diagnosis/auditability.  
> Log failures/unexpected conditions and key state transitions.  
> Do not log sensitive data or repetitive success messages.  
> Show exactly where/why each log is added.

---

## 8) Propose a new dependency (only if needed)
**Prompt**
> I think we may need a new dependency: **[package]** for **[reason]**.  
> Evaluate whether existing approved libraries can solve this.  
> If still needed: provide justification (maintenance/security/long-term impact), alternatives considered, and how it fits the dependency policy.

---

## 9) Architecture boundary check (quick)
**Prompt**
> Review this change for Clean Architecture boundary violations (Web → Business → DAL).  
> Flag any violations and propose a compliant alternative approach.

---

## 10) Tests for a change (focused)
**Prompt**
> Create tests for this change that cover the behavior being modified.  
> Include positive path + relevant negative/edge cases.  
> Avoid trivial coverage-only tests; prioritize confidence on touched code paths.
