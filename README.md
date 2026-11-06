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

## Quick Start

1. **Prerequisites** — See [USAGE-GUIDE.md — Prerequisites](./USAGE-GUIDE.md#prerequisites-enabling-the-agent-plugin-marketplace)
2. **Install** — Via VS Code marketplace (`Ctrl+Shift+P` → "Browse Agent Plugins") or manual copy (see [USAGE-GUIDE.md](./USAGE-GUIDE.md))
3. **Verify** — Open a new Copilot Chat session; agents load automatically

## Available Plugins

| Plugin | Status | Purpose | Mode |
|--------|--------|---------|------|
| `plugin-core` | ✅ Ready | Core constraint mitigation skills + thin agents | Both |
| `plugin-local` | ✅ Ready | Local orchestrator + hidden subagents for local LLMs | Local only |
| `plugin-safety-gates` | ✅ Ready | Safety checklists (CHK-010) | Both |
| `plugin-asset-builder` | ✅ Ready | Create/update marketplace assets | Both |
| `plugin-github-integration` | ✅ Ready | GitHub integration layer (auto-mode agents) | Both |

## Setup Guide

- **Cloud mode:** Install `plugin-core` + `plugin-github-integration` (optional)
- **Local mode:** Install `plugin-core` + `plugin-local`

See [USAGE-GUIDE.md](./USAGE-GUIDE.md) for detailed Local/Cloud setup instructions.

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
