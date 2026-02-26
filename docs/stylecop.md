# A04 StyleCop / Analyzer Policy

StyleCop and analyzers enforce consistent style, readability, and maintainability across the codebase. This document explains **how to work with analyzer rules** without creating noise or churn.

## How to apply this policy

**Apply rigor proportional to the scope of the change:**
- **Small changes**: fix analyzer warnings you touch; avoid unrelated formatting-only churn.
- **Feature/system changes**: keep new/modified code analyzer-clean; address warnings that affect correctness, security, or maintainability.

## Source of truth
- Analyzer configuration lives in the repo (`stylecop.json`, rule set files, and/or project settings).
- This document describes **expected behavior** and the suppression policy.

## Principles
- Prefer **fixing** a violation over suppressing it.
- Avoid broad disables (`NoWarn` for entire projects, wide glob suppressions) unless there is a strong justification.
- Do not use StyleCop as a reason to refactor unrelated code when making a small change.

## Documentation rules (practical guidance)
Document where it adds value:
- **Public APIs** (controllers, public services, public DTOs used across boundaries): document intent, parameters, return values, and notable constraints.
- **Internal/private code**: document only when behavior is non-obvious, risky, or easy to misuse.

If a documentation rule causes excessive noise for low-risk internal code, prefer:
- Narrow rule configuration change (team decision), or
- A targeted suppression with justification

## Suppressions (last resort)

Use suppressions only when:
- The rule is incorrect for the scenario, or
- Fixing it would reduce readability or introduce unnecessary complexity

### Requirements for a suppression
- Suppress the smallest scope possible (single line/member/file).
- Add a clear reason and (where useful) a tracking reference.

Example:
```csharp
#pragma warning disable SA1600 // Reason: Internal record used only for mapping; documentation adds noise.
internal sealed record MappingRow(string Key, string Value);
#pragma warning restore SA1600
```

Do **not**:
- Add blanket suppressions without a reason
- Suppress rules to “get green” when a simple fix exists

## Formatting and ordering
- Keep diffs readable: avoid large whitespace/ordering changes unrelated to the change request.
- Prefer the project’s automated formatting tools (dotnet format / IDE formatter) when doing refactors, not during tiny fixes.

## Updating analyzer rules
Changing analyzer severity/config is a **team-level decision**.
If you propose a change:
- Explain the problem (noise, false positives, inconsistency)
- Show examples from the codebase
- Assess impact (how many files will change, migration approach)
- Prefer incremental rollout over repo-wide churn

## When to pause and ask
If analyzer guidance conflicts with security, architectural boundaries, or runtime correctness, prioritize correctness and explain the trade-off.
