# Plugin: GitHub Integration

**ID:** `plugin-github-integration`  
**Version:** 0.2.0  
**Status:** Ready ✅

## Purpose

Provides GitHub integration abstraction layer for auto-mode operations. Enables marketplace agents to interact with GitHub resources (Issues, Projects, Repositories, PRs) via MCP (primary) or gh CLI (fallback).

## When to Install

Install this plugin for:
- **Cloud Mode:** Enables auto-mode GitHub operations
- **Local Mode:** Optional, for GitHub-integrated workflows

**Prerequisite:** Install `plugin-core` first for foundational skills.

## Architecture

**Abstraction Layer:** All agents communicate through provider interfaces, never directly with MCP or CLI.

**Provider Interfaces:**
- `IssueProvider` — list, get, create, update issues
- `ProjectProvider` — board/card management  
- `RepositoryProvider` — branch, file, search operations
- `PullRequestProvider` — PR lifecycle management

**Implementation Strategy:**
- **Primary:** GitHub MCP tools (via VS Code)
- **Fallback:** `gh` CLI when MCP unavailable
- **Safety:** CHK-010 enforced at abstraction layer

**Reference Workflows:**
- WF-issue-lifecycle — Complete issue lifecycle
- WF-repo-onboarding — Repository onboarding
- WF-adr-lifecycle — ADR lifecycle management
- WF-doc-refactor — Documentation refactoring

## Assets

### Thin-Layer Agents (Workflow Guides)
- github-integration-agent — Visible in VS Code dropdown, orchestrates GitHub workflows

### Hidden Subagents (Orchestrated Only)
- code-implementer — Pins: diff-based-edit, phased-planning
- pr-reviewer — Pins: design-readiness-gate, consistency-check

### Skills (Core Logic)
- github-integration — Auto-detected, provides provider interfaces

> All subagents have `usage: orchestrated` + `user-invocable: false`. They are hidden from VS Code dropdown.

> ⚠️ This plugin is ONLY for GitHub-integrated autonomous pipelines. For manual mode, the existing `plugin-core` assets suffice.
