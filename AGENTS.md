---
name: agent-plugin-marketplace
description: "Agent plugin marketplace for workflow-marketplace repo. Implements three-layer architecture: skills as core logic, thin agents for workflows, hidden local subagents. AssetBuilder for creating/updating assets. Always active."
type: instructions
---

# Agent Plugin Marketplace

This workspace is an **agent plugin marketplace** implementing a **three-layer architecture**. See [ASSETS-SPECIFICATIONS.md](./plugins/plugin-asset-builder/ASSETS-SPECIFICATIONS.md) for the authoritative architecture documentation.

## Plugin Structure

Use the Copilot manifest format. Declare shipped `skills/`, `agents/` and `.mcp.json` components in `plugin.json`. Keep both marketplace catalogues identical. Skills own provider selection; agent body Dependencies document required tools without granting permissions.

### plugin-core (Both Modes)

- **Skills:** bounded-context, brainstorming-strategy, checkpoint-pattern, chunking-strategy, coding-behavior, consistency-check, core-constraints, design-documentation, design-orchestration, design-readiness-gate, diff-based-edit, markdown-quality-gate, phased-planning, requirement-elicitation, requirements-coverage, templates, test-driven-development, token-reduction
- **Thin-Layer Agents:** design-studio, issue-triage

### plugin-local (Local Mode Only)

- **Skills:** local-orchestrator
- **Thin-Layer Agents:** architect-and-adrs, implementation-planner
- **Hidden Subagents:** chunk-processor, phased-planner, context-preservation, memory-librarian, design-chunker, refining-gate, incremental-refactorer

> Hidden subagents pin skills via `skills: []` in Dependencies. Do NOT install plugin-local in cloud mode.

### plugin-safety-gates

- **Skills:** agent-safety-gate (CHK-010 for autonomous actions and CHK-mcp-server for server review)

### plugin-asset-builder

- **Agents:** asset-builder

### plugin-github-integration

- **Skills:** github-integration
- **MCP:** `workflow-github` (GitHub-hosted; client-managed auth, optional `gh` fallback)
- **Thin-Layer Agents:** github-integration-agent
- **Hidden Subagents:** code-implementer, pr-reviewer

### plugin-home-assistant

- **Skills:** home-assistant-diagnostics (read-first, approval-gated action debugging over MCP), home-assistant-config (generic YAML audit and management, packages first, file changes only after exact approval)
- **MCP:** none packaged; the endpoint is per-install, so the operator registers their own Home Assistant connection for diagnostics (guided by the skill, see the plugin README). The config skill needs no MCP

### plugin-shelly

- **Skills:** shelly-pro-scripting (offline authoring; optional read-only inspection with an operator-managed ShellyLanMan bridge)

### plugin-dotnet

- **Skills:** dotnet-conventions (C# design, runtime and testing guidance for .NET 8+ and C# 12+)
- **Skill:** dotnet-mapping (manual, hybrid and Mapperly projections)
- **Skill:** dotnet-api (standalone ASP.NET Core 10+ Minimal APIs, DDD boundaries and OpenAPI 3.1)

### plugin-code-review

- **Skill:** code-review (stack-neutral review, with optional dotnet-conventions for eligible changes)
- **Thin-Layer Agent:** code-reviewer (direct review; does not post PR comments)

## AssetBuilder

When you need to create or update marketplace assets, invoke **asset-builder**:

> "Use asset-builder to create/update a marketplace asset"
> "Invoke the asset-builder for this PLUGIN spec"
> "Create an agent spec using asset-builder"

The asset-builder enforces the canonical schema defined in [ASSETS-SPECIFICATIONS.md](./plugins/plugin-asset-builder/ASSETS-SPECIFICATIONS.md).

## Available Plugins

| Plugin | Version | Description | Status |
|--------|---------|-------------|--------|
| `plugin-core` | 2.0.0 | Core constraint mitigation (both modes) | ✅ Ready |
| `plugin-local` | 2.0.0 | Local LLM support (local mode only) | ✅ Ready |
| `plugin-safety-gates` | 2.0.0 | Autonomy and MCP review checklists | ✅ Ready |
| `plugin-asset-builder` | 2.0.1 | Advise on, create or update marketplace assets | ✅ Ready |
| `plugin-github-integration` | 2.0.0 | GitHub workflows and MCP tools | ✅ Ready |
| `plugin-home-assistant` | 1.0.2 | Home Assistant diagnostics, YAML configuration and scripting guidance | ✅ Ready |
| `plugin-shelly` | 0.1.1 | Standalone Shelly Pro scripting and optional read-only inspection | ✅ Ready |
| `plugin-dotnet` | 0.3.0 | Standalone .NET engineering, mapping and API authoring | ✅ Ready |
| `plugin-code-review` | 0.1.0 | Stack-neutral code reviews with optional .NET guidance | ✅ Ready |

> Planned plugins are tracked separately.
