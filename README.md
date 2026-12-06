# Workflow Marketplace

**A marketplace of agent plugins for VS Code Copilot** that addresses common LLM limitations through a structured three-layer architecture. This repository provides reusable agents and skills that load automatically in Copilot Chat across all your projects, enabling consistent workflow improvements regardless of which repository you're working in.

## What This Solves

Local and cloud LLMs both suffer from fundamental constraints that break workflows:

- **Context overflow** — losing track of information when sessions grow too large
- **Lost state** — failing to remember critical decisions across sessions
- **Dropped requirements** — missing requirements when lists get long

This marketplace provides a **three-layer architecture** to mitigate these issues:

- **Skills** — Core logic/knowledge (auto-detected in both modes)
- **Thin agents** — Workflow guides (visible in VS Code dropdown)
- **Hidden subagents** — Local-only procedures that pin skills for local LLM context

**MCP servers supply tools beneath the skills.** Each plugin uses a [Copilot manifest](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-plugin-reference#pluginjson) that declares the skills, agents and MCP configuration it ships.

## Quick Start

1. **Prerequisites** — See [USAGE-GUIDE.md — Prerequisites](./USAGE-GUIDE.md#prerequisites-enabling-the-agent-plugin-marketplace)
2. **Install** — Register `DoctaShizzle/workflow-marketplace` and install the whole plugin from **Chat: Open Customizations → Plugins** or with Copilot CLI (see [installation guide](USAGE-GUIDE.md)).
3. **Verify** — Open a new Copilot Chat session; agents load automatically

## Available Plugins

| Plugin | Status | Purpose | Mode |
|--------|--------|---------|------|
| `plugin-core` | ✅ Ready | [Design, brainstorming, concise responses, coding and TDD](plugins/plugin-core/README.md) | Both |
| `plugin-local` | ✅ Ready | Local orchestrator + hidden subagents for local LLMs | Local only |
| `plugin-safety-gates` | ✅ Ready | Safety checklists (CHK-010) | Both |
| `plugin-asset-builder` | ✅ Ready | Create/update marketplace assets | Both |
| `plugin-github-integration` | ✅ Ready | GitHub workflows with [bundled remote MCP tools](plugins/plugin-github-integration/README.md#github-mcp-server) | Both, subject to host support |
| `plugin-home-assistant` | ✅ Ready | [Home Assistant](plugins/plugin-home-assistant/README.md) diagnostics, YAML configuration and automation scripting | Both, subject to host support |
| `plugin-shelly` | ✅ Ready | [Shelly Pro device scripting](plugins/plugin-shelly/README.md); no Home Assistant dependency | Both |
| `plugin-dotnet` | ✅ Ready | [.NET conventions](plugins/plugin-dotnet/README.md) for standalone Minimal APIs, OpenAPI 3.1, object mapping, runtime behavior and testing | Both |
| `plugin-code-review` | ✅ Ready | [Code review](plugins/plugin-code-review/README.md) for diffs, PRs and scoped code across stacks | Both |

## Setup Guide
For device-side JavaScript, install [Shelly scripting](plugins/plugin-shelly/README.md) independently of Home Assistant. For Home Assistant YAML scripts and automations, use the [HA scripting guide](plugins/plugin-home-assistant/skills/home-assistant-config/references/KP-ha-scripting.md).

- **Cloud mode:** Install `plugin-core` + `plugin-github-integration` (optional)
- **Local mode:** Install `plugin-core` + `plugin-local`

See [USAGE-GUIDE.md](./USAGE-GUIDE.md) for detailed Local/Cloud setup instructions.

## Cloud Workflow Examples

Your marketplace is optimized for auto-detection. Here's how workflows trigger automatically:

| User Request | Auto-Detected Skills | Workflow Outcome |
|--------------|---------------------|-----------------|
| "Triage this issue" | issue-triage, chunking-strategy, consistency-check | Structured triage form with complexity estimate |
| "Design X" | bounded-context, phased-planning, templates | ADR with clear phases and scope boundaries |
| "Implement Y" | diff-based-edit, chunking-strategy, checkpoint-pattern | Chunked implementation with state persistence |
| "Refactor auth module across 5 files" | diff-based-edit, chunking-strategy, consistency-check, phased-planning | Multi-file refactoring with cross-file validation |
| GitHub issue opened (with .marketplace-hooks.md) | github-integration, issue-triage, CHK-010 | Auto-triage → feature branch → PR with changes |
| "Is my design complete?" | design-readiness-gate, templates, consistency-check | Completeness validation with specific gap identification |

**Key Insight:** Skills auto-detect based on trigger conditions, not model type. Cloud models benefit from full context while skills enforce safe boundaries.

## Roadmap

With the core infrastructure now in place — including asset building and workflow optimization for both local and cloud LLMs — we are expanding to **domain-specific knowledge**:

- **Implementation optimization** — language-specific coding patterns and best practices
- **Testing strategies** — automated test generation and validation workflows
- **Guiding standards** — enforcing project-specific conventions and quality gates
- **Language specialization** — deep support for C#, TypeScript, Python, and other ecosystems

## Developer Resources

- [USAGE-GUIDE.md](./USAGE-GUIDE.md) — Installation and setup
- [CONTRIBUTING.md](./CONTRIBUTING.md) — Asset creation conventions
- [AGENTS.md](./AGENTS.md) — Agent/skill catalog
