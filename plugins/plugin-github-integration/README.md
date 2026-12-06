# Plugin: GitHub Integration

**ID:** `plugin-github-integration`  
**Version:** 2.0.0
**Status:** Ready ✅

## Purpose

Provides GitHub integration abstraction layer for auto-mode operations. Enables marketplace agents to interact with GitHub resources (Issues, Projects, Repositories, PRs) via MCP (primary) or gh CLI (fallback).

## When to Install

Install this plugin for:
- **Cloud Mode:** Enables auto-mode GitHub operations
- **Local Mode:** Optional, for GitHub-integrated workflows

**Prerequisites:** Install `plugin-core` for foundational skills and `plugin-safety-gates` for CHK-010 before auto-mode writes.

## GitHub MCP server

The plugin ships [`workflow-github`](.mcp.json), a Streamable HTTP connection to [GitHub's hosted MCP server](https://github.com/github/github-mcp-server#remote-github-mcp-server) at `https://api.githubcopilot.com/mcp/`. No local server process or workspace MCP configuration is needed. The client must support this transport, permit the endpoint, and handle GitHub sign-in. Authenticate in the host; never paste credentials into this plugin.

In VS Code open **Chat: Open Customizations → MCP Servers** in the intended Copilot session. Review the publisher, enabled tools and GitHub account/scopes before use; allow only the repositories and operations you need. If a personal, workspace or managed GitHub connection already exists, choose **one** approved connection and disable the redundant one using the client controls. Don't copy this definition into personal settings or remove a managed entry.

**Smoke test:** In a new session, select the approved connection and ask the GitHub integration agent to read a known issue in a repository you can access. Inspect the tool call to confirm it used MCP, not `gh`. No write permission is necessary for this check. To stop using the bundled connection, disable the server where supported or disable this plugin. If MCP is unavailable, the skill can offer an authorized `gh` fallback, never to bypass denied access.

## Architecture

**Abstraction Layer:** All agents communicate through provider interfaces, never directly with MCP or CLI.

**Provider Interfaces:**
- `IssueProvider` — list, get, create, update issues
- `ProjectProvider` — board/card management  
- `RepositoryProvider` — branch, file, search operations
- `PullRequestProvider` — PR lifecycle management

**Implementation Strategy:**
- **Primary:** GitHub tools advertised by the selected MCP connection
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
- [code-implementer](agents/code-implementer.agent.md) — applies core coding and TDD skills to an approved plan before committing
- [pr-reviewer](agents/pr-reviewer.agent.md) — checks the diff against design, consistency and requirements coverage

### Skills (Core Logic)
- github-integration — Auto-detected, provides provider interfaces

> All subagents have `usage: orchestrated` + `user-invocable: false`. They are hidden from VS Code dropdown.

> ⚠️ This plugin is ONLY for GitHub-integrated autonomous pipelines. For manual mode, the existing `plugin-core` assets suffice.
