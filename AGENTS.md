---
name: agent-plugin-marketplace
description: "Agent plugin marketplace for workflow-marketplace repo. Implements three-layer architecture: skills as core logic, thin agents for workflows, hidden local subagents. AssetBuilder for creating/updating assets. Always active."
type: instructions
---

# Agent Plugin Marketplace

This workspace is an **agent plugin marketplace** implementing a **three-layer architecture**. See [ASSETS-SPECIFICATIONS.md](./plugins/plugin-asset-builder/ASSETS-SPECIFICATIONS.md) for the authoritative architecture documentation.

## Plugin Structure

Packages target Agent Plugins 1.0. Keep skills in `skills/`, MCP tool providers in root `mcp.json`, and Copilot agents in `com.github.copilot/agents/`. Skills own provider selection; agent body Dependencies document the required tools without granting permissions.

### plugin-core (Both Modes)

- **Skills:** bounded-context, checkpoint-pattern, chunking-strategy, consistency-check, core-constraints, design-readiness-gate, diff-based-edit, markdown-quality-gate, phased-planning, requirements-coverage, templates
- **Thin-Layer Agents:** issue-triage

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

## AssetBuilder

When you need to create or update marketplace assets, invoke **asset-builder**:

> "Use asset-builder to create/update a marketplace asset"
> "Invoke the asset-builder for this PLUGIN spec"
> "Create an agent spec using asset-builder"

The asset-builder enforces the canonical schema defined in [ASSETS-SPECIFICATIONS.md](./plugins/plugin-asset-builder/ASSETS-SPECIFICATIONS.md).

## Available Plugins

| Plugin | Version | Description | Status |
|--------|---------|-------------|--------|
| `plugin-core` | 1.0.0 | Core constraint mitigation (both modes) | ✅ Ready |
| `plugin-local` | 1.0.0 | Local LLM support (local mode only) | ✅ Ready |
| `plugin-safety-gates` | 1.0.0 | Autonomy and MCP review checklists | ✅ Ready |
| `plugin-asset-builder` | 1.0.0 | Create/update marketplace assets | ✅ Ready |
| `plugin-github-integration` | 1.0.0 | GitHub workflows and MCP tools | ✅ Ready |
| `plugin-home-assistant` | 0.2.1 | Home Assistant diagnostics with approval-gated action debugging and YAML config management | ✅ Ready |

> Planned plugins are tracked separately.
