# Workflow Marketplace

A plugin-based marketplace for VS Code Copilot agent customizations. Install agents, skills, knowledge packs, and templates from this repository into your workspace — each one available automatically in Copilot Chat, regardless of which repo you're working in.

## Quick Start

1. Ensure you have the latest GitHub Copilot extension installed (see [USAGE-GUIDE.md — Prerequisites](./USAGE-GUIDE.md#prerequisites-enabling-the-agent-plugin-marketplace))
2. Browse plugins below to find what you need
3. Install using **Agent Plugin Marketplace** (`Ctrl+Shift+P` → "Browse Agent Plugins") or **manual copy** (see [USAGE-GUIDE.md](./USAGE-GUIDE.md))
4. Open a new Copilot Chat session — agents load automatically


### Recommended Install Order

| Step | Plugin | Purpose |
|------|--------|---------|
| 1 | `plugin-local-llm-core` | Core orchestrator + local LLM constraint mitigation. **Install this first.** |
| 2 | `plugin-software-engineering` | End-to-end issue lifecycle (triage → design → plan → implement → review). Requires core. |
| 3 | `plugin-github-integration` | GitHub bridge for auto-mode operations. Requires core. |
| 4 | `plugin-safety-gates` | Pre-execution safety checklists. Optional standalone. |
| 5 | `plugin-asset-builder` | Asset creation harness. Use to grow the marketplace. |

## Available Plugins

### 🌟 `plugin-local-llm-core` — Install First

**Category:** Core constraint mitigation  
**Description:** Fixes local LLM flaws (context overflow, lost state, dropped requirements). The only plugin you need for basic workflow orchestration with a local LLM.

[Full details](plugins/plugin-local-llm-core/README.md)

### `plugin-software-engineering` — Issue Lifecycle Pipeline

**Category:** Full software engineering pipeline  
**Description:** End-to-end processing of GitHub issues into code changes: triage → architecture → planning → implementation → review → coverage → consistency audit → PR creation.

[Full details](plugins/plugin-software-engineering/README.md)

### `plugin-github-integration` — GitHub Bridge

**Category:** GitHub integration layer  
**Description:** Abstraction layer connecting all marketplace agents to real GitHub resources. MCP primary + CLI fallback architecture.

[Full details](plugins/plugin-github-integration/README.md)

### `plugin-safety-gates` — Pre-Execution Checks

**Category:** Safety layer  
**Description:** Autonomy safety gate that loads before any auto-mode action. Small and independent — install even without the full core stack.

[Full details](plugins/plugin-safety-gates/README.md)

### 🌟 `plugin-asset-builder` — Asset Creation Agent

**Category:** Marketplace operations  
**Description:** The agent that creates and maintains all marketplace assets (agents, skills, templates, checklists). Use it to grow the marketplace — add new plugins, update specs, or generate documentation.

[Full details](plugins/plugin-asset-builder/README.md)

## Asset Types

Each plugin packages different asset types that map to VS Code's agent customization conventions:

| Type | File Extension | Installed To | How Loaded |
|------|---------------|--------------|------------|
| **Agent** | `.agent.md` | `workspace/.agents/` | Auto-detected when relevant work is detected |
| **Skill** | `SKILL.md` | `workspace/.agents/skills/` | Auto-detected by Copilot for matching work patterns |
| **Knowledge Pack** | `.md` | `workspace/.agents/knowledge-packs/` | Loaded on demand by agents |
| **Workflow** | `.md` (or `SKILL.md`) | `workspace/.agents/workflows/` | Auto-detected when workflow is needed |
| **Template** | `.prompt.md` | `workspace/.agents/templates/` | Referenced by agents as document templates |
| **Checklist** | `.md` | `workspace/.agents/checklists/` | Loaded by agents before auto-mode actions |
| **Integration Spec** | `.md` | `workspace/integrations/` | Referenced by agent specs only (not user-facing) |

## How Assets Are Used

Every asset has a **usage type** that determines how you interact with it:

| Usage | Meaning | Example |
|-------|---------|---------|
| **Direct** | You invoke it directly (slash command, explicit ask) | AGT-009 MarketplaceContributor — "create a new agent spec" |
| **Hybrid** | Both — you can invoke directly OR auto-detected and triggered by the orchestrator | SKILL-workflow-orchestrator — handles any multi-step task automatically |
| **Orchestrated** | Only used by other agents — never invoked directly; auto-detected when needed | AGT-001 ChunkProcessor — called by AGT-002 during phased planning |

## Plugin Development & Maintenance

This repository is maintained by **AGT-009 MarketplaceContributor** (the `plugin-local-llm-core` agent). When creating or updating assets:

1. Read `CONTRIBUTING.md` for asset creation standards
2. Use `catalog.json` as the single source of truth for registry state
3. Each plugin has its own `PLUGIN.md` manifest listing all packaged assets
4. New agents/skills go into the correct plugin's `assets/` directory

See `CONTRIBUTING.md` for full conventions.

## Architecture

```
workflow-marketplace/                    ← this repository (the marketplace)
├── plugins/                             ← browse here to discover plugins
│   ├── plugin-local-llm-core/          ⭐ Install first
│   ├── plugin-software-engineering/    ← issue lifecycle pipeline
│   ├── plugin-github-integration/      ← GitHub bridge
│   └── plugin-safety-gates/            ← safety checklists
├── plugin-asset-builder/                ← asset creation agent (AGT-009)
├── playbooks/                           ← development roadmap
├── catalog.json                         ← machine-readable registry of all plugins + assets
└── CONTRIBUTING.md                      ← how MarketplaceContributor creates/maintains assets
```

## Install Plugins

Two methods for installing marketplace plugins:

| Method | Best For | Instructions |
|--------|----------|-------------|
| **VS Code Agent Plugin Marketplace (UI)** | Interactive browsing, one-click install | See [USAGE-GUIDE.md — Method 1](./USAGE-GUIDE.md) |
| **Manual file copy** | Reproducible installs, CI/CD, offline use | See [USAGE-GUIDE.md — Method 2](./USAGE-GUIDE.md) |

The VS Code Agent Plugin Marketplace reads `catalog.json` from this repository and dynamically lists all available plugins with descriptions, dependencies, and status. For manual installation, copy asset files to your workspace's `.agents/` directory structure.

## Getting Started as a Developer

1. Clone this repo to your workspace or any directory
2. Install `plugin-local-llm-core` first: copy all files from `plugins/plugin-local-llm-core/assets/` to your workspace's `.agents/` directory (preserving subdirectory structure)
3. Open VS Code — the orchestrator skill loads automatically on next Copilot Chat session
4. Test: ask "help me plan a complex feature" → orchestrator should activate
5. Add other plugins as needed

## Status

| Plugin | Status |
|--------|--------|
| `plugin-local-llm-core` | **Ready** — orchestrator, 6 agents, knowledge packs |
| `plugin-safety-gates` | **Ready** — autonomy safety gates |
| `plugin-software-engineering` | **Draft** — agent specs in catalog.json, implementation pending playbook execution |
| `plugin-github-integration` | **Draft** — provider spec + agent in catalog.json, implementation pending |
| `plugin-asset-builder` | **Ready** — AGT-009 for growing the marketplace |
