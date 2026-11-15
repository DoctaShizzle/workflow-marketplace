---
name: agent-plugin-marketplace
description: "Agent plugin marketplace for workflow-marketplace repo. Implements three-layer architecture: skills as core logic, thin agents for workflows, hidden local subagents. AssetBuilder for creating/updating assets. Always active."
type: instructions
---

# Agent Plugin Marketplace

This workspace is an **agent plugin marketplace** implementing a **three-layer architecture**. See [ASSETS-SPECIFICATIONS.md](./plugins/plugin-asset-builder/ASSETS-SPECIFICATIONS.md) for the authoritative architecture documentation.

## Plugin Structure

### plugin-core (Both Modes)

- **Skills:** bounded-context, checkpoint-pattern, chunking-strategy, consistency-check, core-constraints, design-readiness-gate, diff-based-edit, markdown-quality-gate, phased-planning, requirements-coverage, templates
- **Thin-Layer Agents:** issue-triage

### plugin-local (Local Mode Only)

- **Skills:** local-orchestrator
- **Thin-Layer Agents:** architect-and-adrs, implementation-planner
- **Hidden Subagents:** chunk-processor, phased-planner, context-preservation, memory-librarian, design-chunker, refining-gate, incremental-refactorer

> Hidden subagents pin skills via `skills: []` in Dependencies. Do NOT install plugin-local in cloud mode.

### plugin-safety-gates

- **Skills:** agent-safety-gate (with CHK-010 reference)

### plugin-asset-builder

- **Agents:** asset-builder

### plugin-github-integration

- **Skills:** github-integration
- **Thin-Layer Agents:** github-integration-agent
- **Hidden Subagents:** code-implementer, pr-reviewer

## AssetBuilder

When you need to create or update marketplace assets, invoke **asset-builder**:

> "Use asset-builder to create/update a marketplace asset"
> "Invoke the asset-builder for this PLUGIN spec"
> "Create an agent spec using asset-builder"

The asset-builder enforces the canonical schema defined in [ASSETS-SPECIFICATIONS.md](./plugins/plugin-asset-builder/ASSETS-SPECIFICATIONS.md).

## Available Plugins

| Plugin | Version | Description | Status |
|--------|---------|-------------|--------|
| `plugin-core` | 0.4.2 | Core constraint mitigation (both modes) | ✅ Ready |
| `plugin-local` | 0.3.0 | Local LLM support (local mode only) | ✅ Ready |
| `plugin-safety-gates` | 0.1.0 | Safety checklists | ✅ Ready |
| `plugin-asset-builder` | 0.2.0 | Create/update marketplace assets | ✅ Ready |
| `plugin-github-integration` | 0.2.0 | GitHub workflow guidance | ✅ Ready |

> Planned plugins are tracked separately.
