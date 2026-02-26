# Demo Application Dependency Policy
This policy explains **how to choose, add, and update dependencies** for the Demo solution. It is written as **decision rules** so it can be applied consistently by humans and AI tools.

## Source of truth
- Exact dependency versions live in the repo (`*.csproj`, `Directory.Packages.props` if present, `package.json`, lockfiles).
- This document defines **what is acceptable and what process to follow**.

## Core decision rule (most important)
**Do not introduce a new dependency unless existing libraries and platform features are insufficient.**

If proposing a new dependency, you must:
1. Explain the gap it solves and why current dependencies are insufficient.
2. Compare at least one alternative (including “do nothing” / implement in-house if small).
3. Consider maintenance, security, license, support and long-term impact.
4. Prefer already-approved, widely adopted, well-maintained libraries.

## Approval expectations
- **Low-risk additions** (well-known, permissive license, small surface area) require a standard code review.
- **Higher-risk additions** (auth/security, codegen, runtime weaving, native bindings, large frameworks) require architecture + security review.
- If a dependency is **deprecated** or unmaintained, do not introduce it; if it already exists, propose a migration plan.

## .NET Backend

### Preferred platform defaults
Prefer built-in platform features unless a library provides clear benefit:
- `Microsoft.Extensions.*` patterns for DI/config/logging
- `HttpClientFactory` patterns for HTTP

### Prohibited / restricted packages (examples)
Do not introduce:
- Legacy `EntityFramework` (use `EntityFrameworkCore`)
- `System.Web.*` (not compatible with modern .NET)
- Packages with known critical vulnerabilities (unless a documented exception is approved)
- Copyleft licenses (AGPL is prohibited; GPL/LGPL require legal approval)

## Angular / Frontend

### Guidance
- Prefer Angular and TypeScript-native solutions over DOM-manipulation libraries.
- Avoid adding UI libraries for single small widgets if the existing component set can cover it.

### Prohibited / restricted packages (examples)
Do not introduce:
- `jquery` (use Angular/TypeScript patterns)
- Deprecated frameworks or abandoned UI/testing libraries
- Packages that require unsafe runtime privileges or broad browser permissions without review

## License policy (summary)

### Generally allowed (typical)
- MIT
- Apache 2.0
- BSD (2/3 clause)
- ISC
- Microsoft Software License (as applicable)

### Restricted
- GPL / LGPL (requires legal approval)
- Commercial licenses (requires procurement approval)

### Prohibited
- AGPL

## Versioning and updates

### Update rules
- **Patch updates**: encouraged, especially for security fixes (verify tests).
- **Minor updates**: allowed with testing and basic regression check.
- **Major updates**: require an explicit change plan (breaking changes, migration steps, rollback plan).
- **Pre-release versions**: avoid in production unless explicitly approved for a time-bounded reason.

### Security updates
- Address critical vulnerability fixes promptly.
- If a fix requires a major version bump, document the trade-off and mitigation plan.

## Adding a new dependency (required PR checklist)
Include in the PR description:
- Why this dependency is needed (the specific gap)
- Alternatives considered (and why they were rejected)
- License type and any implications
- Security posture (maintenance activity, known CVEs if relevant)
- Impact scope (where it will be used)
- Rollback plan (how to remove/replace if needed)

## Lockfiles and reproducibility
- Do not edit lockfiles manually unless required.
- Keep builds reproducible; commit lockfile changes that result from approved dependency updates.

## When to pause and ask
If the request involves auth, crypto, PII handling, network security, or a dependency that changes runtime behavior broadly, pause and request clarification/approval before implementing.
