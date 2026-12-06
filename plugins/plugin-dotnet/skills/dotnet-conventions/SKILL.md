---
name: dotnet-conventions
description: "Core logic skill: apply C# design, runtime and testing conventions to .NET 8+ projects using C# 12+. Load directly when implementing, debugging, refactoring or reviewing an application, API, library or framework."
---

# Skill: .NET Conventions

## Metadata

| Field | Value |
|-------|-------|
| Usage | direct |
| Status | ready |
| Category | Constraints |
| Dependencies | None |

### Trigger Conditions

| Request | Guidance |
|---------|----------|
| Implement or review a C# change | Inspect the affected projects and the nearest comparable code before suggesting a design. |
| Diagnose an API, worker or library behavior | Trace the failing operation and its lifetime across the relevant boundaries. |
| Add or change tests | Identify the public behavior and recommend an appropriate test style. |

## Workflow

1. Establish the effective target frameworks and language version for **each affected project**, including inherited properties, conditional settings and SDK language defaults. All affected targets must be .NET 8+ and C# 12+. For a lower, mixed or unresolved target, explain the limitation rather than applying these rules or proposing an upgrade. Unrelated older projects do not disqualify the change.
2. Identify the behavior the caller needs to preserve or change. Use the actual project references, entry points, analyzer settings and adjacent tests; do not prescribe a solution layout, base class, API package or project generator.
3. Consult only the relevant guidance:
   - [Design, dependencies, naming and documentation](references/design-and-dependencies.md)
   - [Async, resource ownership, DI, configuration and errors](references/runtime-and-hosting.md)
   - [Testing conventions and choice of test style](references/testing-conventions.md)
   - [Manual, hybrid and Mapperly mapping](../dotnet-mapping/SKILL.md) for object projections and mapping diagnostics
4. For edits, run the narrowest repository-supported build, tests and applicable formatter/analyzer checks covering the change. For multi-target code account for each affected target. Inspect changed-file diagnostics; fix scoped issues rather than suppressing them. If a check cannot run, say which one and why.
5. For reviews, lead with the observable consequence, the location and the smallest useful correction. Distinguish a compiler or repository requirement from a recommendation. For implementation, report the behavior changed, verification performed and remaining uncertainty; do not append a separate style report unless requested.
