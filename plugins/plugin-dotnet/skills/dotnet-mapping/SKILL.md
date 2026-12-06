---
name: dotnet-mapping
description: "Core logic skill: choose, implement, diagnose or review manual, hybrid and Mapperly object mappings in .NET 8+ with C# 12+. Load directly for DTO projections, member conversions or source-generator diagnostics."
---

# Skill: .NET mapping

| Metadata | Value |
|----------|-------|
| Usage | direct |
| Status | ready |
| Category | Implementation |
| Dependencies | No external skill or service; generated mappings require Riok.Mapperly in the consuming project |

### Trigger Conditions

| Request | First step |
|---------|------------|
| Add a mapping | Compare the types and inspect nearby mappings in the owning feature. |
| Change a projection or diagnose an incorrect value | Follow one value from input through the existing mapper to the caller that observes it. Keep the existing strategy. |
| Review a mapper or generator warning | Identify the affected direction, member and target framework. Distinguish compiler evidence from assumptions about the output. |

Use the [conventions skill's eligibility check](../dotnet-conventions/SKILL.md) for all affected projects. Do not change frameworks, add a runtime mapper, convert existing mappings between strategies or clean up registrations as part of this workflow.

## Choose a strategy for a new mapping

| Strategy | Choose it when | Trade-off |
|----------|----------------|-----------|
| Manual | A small constructor expresses the whole projection, or most values need restructuring. | Every assignment is visible, but a newly added optional member may be missed. |
| Mapperly | The models mostly correspond, including repeatable nested mappings, with a few renames or intentional omissions. | Generated assignments and build diagnostics reduce repetition; matching types alone cannot detect two values with different meanings. |
| Hybrid | Most members correspond but a few need a deliberate default, normalization or combination. | Generate the ordinary assignments. Make exceptions visible without maintaining a second copy of the whole mapping. |

Honor an explicit choice. Otherwise recommend one approach based on the actual shapes and local usage, explain why, and confirm once for the feature before writing code. Check the consuming project's effective package references, not just whether another project uses Mapperly. If generation requires a new dependency, name it in the same decision and obtain approval before adding it. Follow local central versioning and analyzer/build-only package conventions. Manual mapping needs no package.

## Implement the contract

- Start with the **direction** and the caller: creating an object, updating one and projecting a response can have different rules for the same member. Do not infer an inverse mapping. Keep transport and generated client types at their boundary; put conversion in feature-owned code, not in a generated model or service reference.
- Identify renames, nested paths, ignored or defaulted members, enum meanings and units. For a missing value, distinguish absence, a documented fallback, rejection and (on update) leaving the old value intact. Do not erase the distinction with `!`, an empty string or a global null policy. Preserve collection order, duplicates, missing versus empty collections, nullable elements and ownership when these are observable.
- **Manual:** prefer a synchronous constructor call or initializer. For example, if `SlotLabel` takes `(Start, End)` but a legacy input exposes `Until` before `From`, use named arguments: `new SlotLabel(Start: input.From, End: input.Until)`. Account for each destination member, including intentional defaults. Reuse a nested conversion rather than repeating assignments.
- **Mapperly:** prefer a directly annotated static partial class with a partial mapping method for a stateless projection. Use a concrete instance mapper only for a real instance dependency, not to wrap a static method for DI. Let matching members map by convention; express actual renames with member-safe names, e.g. `[MapProperty(nameof(Slot.From), nameof(SlotDto.Start))]`. Check attribute support, constructor accessibility and helper selection against the resolved generator version. Ignore an unmapped member only when its value is deliberately outside this direction's contract.
- **Hybrid:** keep the generated method responsible for the matching values. If only a display label needs trimming, select a named, pure conversion for **that member**, not a general `string` conversion that also trims identifiers. For a value composed from several fields, a handwritten entry method can compute the value and compose the generated projection. Give each destination member one owner; avoid generating a placeholder and silently overwriting it. Verify which helper the generator selected.
- Keep fetching, authorization, business decisions and writes in the consuming operation. Pass their results to the mapper as data. Do not introduce I/O, clock reads, logging or mutation of the source inside a conversion. For a query projection, verify provider translation separately: a helper that works on in-memory objects may not translate.

## Verify and report

1. For a bug, reproduce the wrong result or first actionable diagnostic. Use the real mapper through the caller where practical; see [mapping test guidance](../dotnet-conventions/references/testing-conventions.md#what-to-exercise-at-common-boundaries). Assert distinguishable input values and the meaningful edge case. For the trim example, give both fields surrounding spaces and assert that only the label changes.
2. Build the affected projects and targets with nullable analysis and repository analyzers enabled. For Mapperly and hybrid changes, ensure generation actually ran, inspect the compiler's Mapperly diagnostics, and inspect the generated assignment when helper selection or null handling is uncertain. Correct the rule rather than suppressing the warning. These generator checks do not apply to manual mappings.
3. Run the affected behavior tests and verify cases executed. Report the strategy, contract decisions, tests and diagnostic evidence actually obtained, and any unverified target or value. A successful build alone does not establish correct output.
