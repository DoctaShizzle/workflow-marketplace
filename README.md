# Workflow Marketplace

A plugin marketplace for VS Code Copilot agent customizations. Install agents and skills from this repository — each one loads automatically in Copilot Chat, regardless of which repo you're working in.

## Quick Start

1. Ensure you have the latest GitHub Copilot extension installed (see [USAGE-GUIDE.md — Prerequisites](./USAGE-GUIDE.md#prerequisites-enabling-the-agent-plugin-marketplace))
2. Browse plugins to find what you need
3. Install using **Agent Plugin Marketplace** (`Ctrl+Shift+P` → "Browse Agent Plugins") or **manual copy** (see [USAGE-GUIDE.md](./USAGE-GUIDE.md))
4. Open a new Copilot Chat session — agents load automatically

## Plugin Assets

| Type | File Pattern | How Loaded |
|------|-------------|------------|
| **Agent** | `.agent.md` | Auto-detected for relevant work, or invoked directly |
| **Skill** | `SKILL.md` in a plugin's `skills/<name>/` folder | Auto-detected by Copilot for matching work patterns |

> ⚠️ Only agents and skills are native plugin components. Checklists, prompts, templates, knowledge packs, and workflows are reference files bundled inside a skill's `references/` folder — they cannot be installed independently.

## Usage Modes

| Mode | Meaning | Example |
|------|---------|---------|
| **Direct** | You invoke explicitly | AGT-009 MarketplaceContributor — "create a new agent spec" |
| **Hybrid** | Invoked directly OR auto-detected by orchestrator | main-orchestrator skill — handles any multi-step task automatically |
| **Orchestrated** | Only used by other agents — never called directly | AGT-001 ChunkProcessor — called by AGT-002 during phased planning |

## Developer Resources

- [**USAGE-GUIDE.md**](./USAGE-GUIDE.md) — Installation methods (VS Code marketplace or manual copy)
- [**CONTRIBUTING.md**](./CONTRIBUTING.md) → points to [ASSETS-SPECIFICATIONS.md](./plugins/plugin-asset-builder/ASSETS-SPECIFICATIONS.md) for asset creation standards