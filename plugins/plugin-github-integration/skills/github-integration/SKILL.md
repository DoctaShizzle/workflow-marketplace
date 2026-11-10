---
name: github-integration
description: "Integration skill: GitHub abstraction layer with provider interfaces (Issue, Project, Repo, PR). Primarily orchestrated by github-integration-agent, but can be loaded directly for GitHub operations with proper authentication."
usage: hybrid
---

# Skill: GitHub Integration

## Metadata

| Field | Value |
|-------|-------|
| Usage | hybrid |
| Status | ready |
| Created | 2026-11-06 |
| Category | Integration |
| Dependencies | agent-safety-gate |
| KnowledgePacks | [] |

## Purpose

**The bridge between marketplace agents and real GitHub resources.** This skill provides a unified abstraction layer that allows agents to work with GitHub without knowing the implementation details (MCP vs CLI). It enforces safety rules (CHK-010) at the abstraction layer, not per-agent.

**Core Principle:** Agents reference **interfaces**, not implementations. This allows swapping MCP for CLI (or any future provider) without rewriting agent specs.

## Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| User requests GitHub operation (e.g., "triage this issue", "create PR") | Auto-detect if running in VS Code with GitHub MCP extension |
| Agent needs to fetch GitHub data | Auto-invoke via provider interface |
| `github-integration-agent` is active | Always loaded as dependency |
| `.marketplace-hooks.md` exists in workspace root | Auto-mode GitHub workflows enabled |
| GitHub event triggers (issue opened, PR created) | Auto-load for event processing |
| Cloud-based VS Code session detected | Prefer MCP primary implementation |

**Keywords:** `github`, `issue`, `pr`, `pull request`, `repository`, `gh`, `mcp`, "GitHub workflow", "auto-mode"

## Provider Interfaces

### IssueProvider

Methods available to agents:
- `listIssues(repo, filters)` → Issue[]
- `getIssue(repo, issueNumber)` → Issue
- `createIssue(repo, title, body, labels?)` → Issue
- `updateIssue(repo, issueNumber, updates)` → void
- `addLabel(repo, issueNumber, label)` → void
- `addComment(repo, issueNumber, comment)` → Comment

### ProjectProvider

Methods:
- `getProjectBoard(repo, projectNumber?)` → ProjectBoard
- `listCards(projectId)` → Card[]
- `getCard(projectId, cardId)` → Card
- `createCard(projectId, title, content)` → Card
- `moveCard(projectId, cardId, columnId)` → void
- `updateCard(projectId, cardId, updates)` → void

### RepositoryProvider

Methods:
- `listBranches(repo)` → Branch[]
- `createBranch(repo, baseBranch, newBranchName)` → Branch
- `getFile(repo, path, branch?)` → FileContent
- `getDirContents(repo, path, branch?)` → FileEntry[]
- `searchCode(repo, query)` → SearchResult[]
- `listFiles(repo, path, recursive?)` → FileEntry[]

### PullRequestProvider

Methods:
- `listPRs(repo, filters?)` → PR[]
- `getPR(repo, prNumber)` → PR (includes diff, comments, status checks)
- `createPR(repo, title, body, headBranch, baseBranch)` → PR
- `updatePR(repo, prNumber, updates)` → void
- `addComment(repo, prNumber, comment)` → Comment
- `requestReviewers(repo, prNumber, reviewers)` → void
- `mergePR(repo, prNumber, strategy?)` → void

## Implementation Contract

### MCP Implementation (Primary)

- Uses VS Code's GitHub MCP tools (`mcp_github_*` namespace)
- Handles authentication via VS Code's existing GitHub auth (no additional config)
- Respects GitHub API rate limits; queues requests if needed
- Falls back to CLI when MCP endpoint unavailable

**Required VS Code Extensions:** GitHub Copilot with MCP support, GitHub extension

### CLI Fallback Implementation

- Wraps all `gh` CLI commands with try/catch and clear error messages
- Uses JSON output mode where available for reliable parsing
- Requires `gh auth login` before use (checks with `gh auth status`)
- Rate limits: Respects GitHub API limits with 20% buffer

**Error Handling:** If gh CLI is not installed, provides clear installation guidance to user.

## Safety Rules (Non-Negotiable)

1. **NEVER write to protected branches** (main, master, production, release/*) — always create feature branches
2. **All changes go through PRs** — no direct commits to default branches
3. **CHK-010 MUST run before every file modification** in auto mode
4. **No deletions without separate safety review** — deletions require explicit confirmation
5. **Scope enforcement:** Maximum 5 files per logical operation to prevent context overflow
6. **Rate limiting:** Respect GitHub API limits; add 20% buffer for safety

## Provider Registry

| Provider | Type | Priority | Status | Fallback To |
|----------|------|----------|--------|-------------|
| mcp-github | primary | 1 | Active | gh-cli-fallback |
| gh-cli-fallback | fallback | 2 | Active | — |

## Input/Output Contract

**Input:** Agent specifies provider interface method + parameters (JSON or structured markdown)

**Output:** 
- Success: Returns structured data matching interface contract
- Failure: Returns error with `code`, `message`, `provider`, `suggestion`

**Error Format:**
```json
{
  "error": true,
  "code": "PROVIDER_UNAVAILABLE",
  "message": "GitHub MCP not available",
  "provider": "mcp-github",
  "suggestion": "Install GitHub Copilot extension or use gh CLI"
}
```

## When NOT to Activate This Skill

- No GitHub repository in workspace
- User has not authenticated with GitHub
- Operation is outside GitHub scope (e.g., local file-only tasks)

---

**Note:** This skill is environment-agnostic — it works identically in local and cloud modes, with the abstraction layer handling the implementation differences.
