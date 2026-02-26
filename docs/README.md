# Demo Reference Documentation

This folder contains reference docs used by both **developers** and **AI coding assistants**. The goal is to make expectations clear without adding unnecessary noise.

## What to read first
1. **`.github/copilot-instructions.md`** — the primary Copilot instruction file (auto-detected by GitHub Copilot).
2. **`architecture.md`** — architectural boundaries and patterns (what is allowed / not allowed).
3. **`coding-standards.md`** — coding standards for backend + frontend.
4. Use the remaining docs as needed.

## Files in this folder
- **`architecture.md`** — architecture boundaries, layering, and decisions
- **`api-spec.md`** — API conventions, error handling, and examples
- **`coding-standards.md`** — C# + TypeScript/Angular standards
- **`dependency-policy.md`** — dependency selection + update policy
- **`stylecop.md`** — analyzer policy and suppression guidance
- **`ui-automation.md`** — UI test strategy and selector guidance
- **`common-prompts.md`** — prompt snippets for common dev tasks

## How to use these docs in PRs
- Apply rigor proportional to scope:
  - Small changes: keep it focused; avoid unrelated scaffolding or mass formatting.
  - Feature/system changes: cover validation, security, tests, and observability for changed behavior.
- If a request conflicts with architecture/security rules:
  1. Explain the constraint.
  2. Propose a compliant alternative.
  3. Ask for clarification when needed.
