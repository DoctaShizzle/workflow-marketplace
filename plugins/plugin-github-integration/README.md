# Plugin: GitHub Integration

**ID:** `plugin-github-integration`  
**Category:** GitHub bridge for all agents  
**Version:** 0.1.0  
**Dependencies:** `plugin-local-llm-core` (install this first)  
**Install Order:** 3  
**Status:** Draft — assets created during playbook execution (Phase 4)

## Purpose

The abstraction layer connecting all marketplace agents to real GitHub resources. Provides MCP primary + CLI fallback architecture so auto-mode operations never depend on a single implementation.

## When to Install

Install this if you:
- Need auto-mode to operate against real GitHub repositories
- Want to create branches, PRs, and manage issues from Chat
- Plan to use the full issue lifecycle pipeline in autonomous mode

## What This Installs

| Asset | Type | Install To | How Used |
|-------|------|-----------|----------|
| GH-ABSTRACTION.md | integration-spec | `integrations/` | Orchestrated — contract for all auto-mode GitHub ops |
| AGT-016 ProjectBoardAgent | agent | `.agents/` | **Hybrid** — auto-detected + invokable for board management |

## Installation

```
.
├── integrations/              ← create this folder
│   └── GH-ABSTRACTION.md      ← from assets/specs/
├── .agents/
│   └── AGT-016.agent.md       ← from assets/project-board/
```

## Usage Type Legend

| Usage | How you interact with it |
|-------|-------------------------|
| **Direct** | Explicitly invoke (e.g., "show my project board") |
| **Hybrid** | Auto-detected OR you can invoke directly |
| **Orchestrated** | Only used by other agents — never invoked directly |
