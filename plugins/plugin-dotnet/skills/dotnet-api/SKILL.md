---
name: dotnet-api
description: "Core logic skill: design, implement or review standalone ASP.NET Core Minimal APIs with domain-driven boundaries, feature endpoints, Microsoft OpenAPI 3.1 and Swagger UI. Load directly for a new API or a change to an existing HTTP contract."
---

# Skill: Standalone .NET APIs

| Field | Value |
|-------|-------|
| Usage | direct |
| Status | ready |
| Dependencies | Bundled .NET conventions and mapping skills; no corporate template, libraries, tools or services |

### Trigger Conditions

| Request | Start here |
|---------|------------|
| Build a standalone API | Identify the capability, consumer and first use case. Deliver one working route through the layers before repeating the pattern. |
| Add or change an endpoint | Trace the existing route, use case, boundary mappings and wire contract. Preserve unrelated routes and conventions. |
| Design or review an API | Compare the dependency graph, HTTP behavior and **emitted** document. Report discrepancies rather than scaffolding a new solution. |

**Baseline:** use the ASP.NET Core Web SDK on .NET 10 or later with a compatible `Microsoft.AspNetCore.OpenApi` release for native OpenAPI 3.1. Inspect the effective SDK, target, package management and nullable settings first. For an older host, separate applicable design advice from the unsupported generator baseline; do not silently upgrade. The sibling [.NET conventions](../dotnet-conventions/SKILL.md) have a different minimum.

## Workflow

1. Agree what the consumer can observe: resource, method, URI, identity/access policy, input, success, expected failures and persistence needs. For an existing route inspect callers/tests; for a new API ask about consequential unknowns rather than assuming anonymous access, storage or business rules.
2. Use [layers and mapping](references/layers-and-mapping.md) to place the use case and its dependencies. Apply [dotnet-mapping](../dotnet-mapping/SKILL.md) at each real model boundary. Select the simplest design that can enforce the business rules.
3. Implement the use case and [feature endpoint](references/endpoints-and-results.md). Register routes explicitly in the host; keep handlers stateless. Return ordinary success representations and status codes, not a universal envelope. Translate expected application outcomes to HTTP only at the edge.
4. Wire [hosting, OpenAPI and Swagger UI](references/openapi-and-host.md). Document the **same** routes, formats and policies the host actually serves. Keep interactive documentation development-only unless deployment explicitly requires secured access.
5. Verify in layers: unit-test meaningful domain invariants; test the use case's success and refusal paths; use a real HTTP test host (for example `WebApplicationFactory<Program>`) for routing, serialization, validation, access control and Problem Details. Replace external adapters, not the handler or mapper under test. Test persistence constraints against the chosen provider when behavior depends on it.
6. Build and run the affected tests. Fetch the actual OpenAPI document and check its version, paths, schemas, content types and status codes against HTTP responses. For a protected route test anonymous, forbidden and permitted callers. For changes to shipped APIs check compatibility with consumers before accepting removals or changes in requiredness, names, enum values or status codes.

Return the implemented route or design, where its rules and mappings live, the public packages needed, and the evidence obtained. Name checks not run. Neither a green build nor a working Swagger page proves the contract.
