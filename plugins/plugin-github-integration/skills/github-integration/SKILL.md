---
name: github-integration
description: "Integration skill: GitHub abstraction layer with provider interfaces (Issue, Project, Repo, PR). Primarily orchestrated by github-integration-agent, but can be loaded directly for GitHub operations with proper authentication."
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
| MCP | `mcp: [workflow-github]` (provided by `plugin-github-integration`; preferred, optional when using `gh`) |
| KnowledgePacks | [] |

## Purpose

**The bridge between marketplace agents and real GitHub resources.** This skill provides a unified abstraction layer that allows agents to work with GitHub without knowing the implementation details (MCP vs CLI). It enforces safety rules (CHK-010) at the abstraction layer, not per-agent.

**Core Principle:** Agents reference **interfaces**, not implementations. This allows swapping MCP for CLI (or any future provider) without rewriting agent specs.

## Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| User requests GitHub operation (e.g., "triage this issue", "create PR") | Discover available GitHub capabilities in the current session |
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

- Prefer `workflow-github` from this plugin's root `.mcp.json`, or the user's selected, equivalent trusted GitHub connection. Use only one connection per operation.
- Discover tool names and input schemas advertised by that connection and select the capability needed for the provider method. Do not infer tool names from a server ID, assume every method is available, or expand permissions automatically.
- Use the client's auth flow; verify account and repository scope. On denied approval, auth, policy or tool restriction, stop and report it. Never switch credentials or providers to bypass restrictions.
- When the client lacks transport support or the endpoint is unreachable **before execution**, offer `gh` if authorized for this task. Do not replay a write after an ambiguous result; check state first. Respect rate limits with either provider.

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
| workflow-github | primary | 1 | If enabled and authorized | gh-cli-fallback on transport unavailability only |
| gh-cli-fallback | fallback | 2 | If installed and authorized | — |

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
  "provider": "workflow-github",
  "suggestion": "Check server enablement, client transport support and sign-in."
}
```

## When NOT to Activate This Skill

- No GitHub repository in workspace
- User has not authenticated with GitHub
- Operation is outside GitHub scope (e.g., local file-only tasks)

---

**Note:** This skill is environment-agnostic — it works identically in local and cloud modes, with the abstraction layer handling the implementation differences.
