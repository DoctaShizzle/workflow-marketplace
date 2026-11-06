# Workflow Marketplace

A plugin marketplace for VS Code Copilot agent customizations. Install agents and skills from this repository — each one loads automatically in Copilot Chat, regardless of which repo you're working in.

## Quick Start

1. **Prerequisites** — See [USAGE-GUIDE.md — Prerequisites](./USAGE-GUIDE.md#prerequisites-enabling-the-agent-plugin-marketplace)
2. **Install** — Via VS Code marketplace (`Ctrl+Shift+P` → "Browse Agent Plugins") or manual copy (see [USAGE-GUIDE.md](./USAGE-GUIDE.md))
3. **Verify** — Open a new Copilot Chat session; agents load automatically

## Overview

**Architecture:** Skills as core logic/knowledge layer, thin agents for workflows, hidden subagents for local LLMs. See [ASSETS-SPECIFICATIONS.md](./plugins/plugin-asset-builder/ASSETS-SPECIFICATIONS.md) for the authoritative three-layer model.

**Installation:** See [USAGE-GUIDE.md](./USAGE-GUIDE.md) for Local/Cloud setup instructions.

**Contributing:** See [CONTRIBUTING.md](./CONTRIBUTING.md) for asset creation standards.

## Available Plugins

| Plugin | Status | Purpose |
|--------|--------|---------|
| `plugin-core` | ✅ Ready | Core constraint mitigation (both modes) |
| `plugin-local` | ✅ Ready | Local LLM support (local mode only) |
| `plugin-safety-gates` | ✅ Ready | Safety checklists |
| `plugin-asset-builder` | ✅ Ready | Create/update assets |
| `plugin-github-integration` | ✅ Ready | GitHub integration layer |

> Planned plugins tracked in `playbooks/INDEX.md`

## Developer Resources

- [USAGE-GUIDE.md](./USAGE-GUIDE.md) — Installation and setup
- [CONTRIBUTING.md](./CONTRIBUTING.md) — Asset creation conventions
- [AGENTS.md](./AGENTS.md) — Agent/skill catalog

