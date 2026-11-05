---
description: "Build GitHub integration abstraction layer — enables all auto-mode operations via MCP (primary) and gh CLI (fallback). Bridge between marketplace agents and GitHub resources."
usage: orchestrated
status: ready
created: 2026-11-05
---

# Playbook: PHASE-04-GitHubIntegrationLayer

## Metadata

| Field | Value |
|-------|-------|
| Phase | 4 |
| Status | Ready to execute |
| Patched by | Marketplace-Evolution-Roadmap review: confirms MCP/CLI distinction |
| Depends On | None — can run in parallel with Phase 2-3 if desired, but must complete before any auto-mode execution agent |

## Roadmap Alignment Notes

The roadmap confirms the exact architecture we designed:
- **GitHub MCP = preferred** (matches our primary implementation)
- **GitHub CLI = fallback** (matches our gh-cli-fallback implementation)

This is not optional — the roadmap explicitly states "The marketplace must never depend on a single implementation." Our abstraction layer approach satisfies this.

### What to watch for during execution

When building PHASE-04, ensure:
1. The abstraction layer defines interfaces BEFORE implementations (what we have in GH-ABSTRACTION.md)
2. Both MCP and CLI support the same four provider interfaces (Issue/Project/Repo/PR)
3. Error messages are clear when gh CLI is not installed (we've seen exit code 1 issues with `gh auth login`)
4. Rate limiting is handled at the abstraction layer, not per-agent

## Objective

Build the GitHub integration abstraction layer that enables all auto-mode operations. This is the bridge between marketplace agents and real GitHub resources. Must support both MCP (primary) and gh CLI (fallback).

## Prerequisites

- Phase 1 (DualModeSystem) completed: mode system works in SKILL-workflow-orchestrator.md
- CHK-010-AutonomySafetyChecklist exists (from Phase 1)

> **Phase 9 note:** This phase creates doc files in orchestration/integrations/ with no AGT numbering — check Phase 9 for the exact naming convention.

**Note:** While this phase can technically run in parallel with Phases 2-3, I recommend sequencing it after Phase 3 because the integration layer's interface contract will be informed by what agents actually need from GitHub.

## Artifacts to Create/Modify

### 1. GH-ABSTRACTION.md — Provider Interface (`orchestration/integrations/GH-ABSTRACTION.md`)

```markdown
# GitHub Integration Abstraction Layer

All marketplace auto-mode agents MUST communicate through this layer, never directly with gh CLI or MCP APIs. This allows implementation swaps without rewriting agent specs.

## Provider Interfaces

### IssueProvider
Methods:
- listIssues(repo, filters) → Issue[]
- getIssue(repo, issueNumber) → Issue
- createIssue(repo, title, body) → Issue (returns PR number if linked)
- updateIssue(repo, issueNumber, updates) → void
- addLabel(repo, issueNumber, label) → void

### ProjectProvider
Methods:
- getProjectBoard(repo) → ProjectBoard
- moveCard(projectId, cardId, columnId) → void
- createCard(projectId, title, content) → Card

### RepositoryProvider  
Methods:
- listBranches(repo) → Branch[]
- createBranch(repo, baseBranch, newBranchName) → Branch
- getFile(repo, path, branch?) → FileContent
- getDirContents(repo, path, branch?) → FileEntry[]
- searchCode(repo, query) → SearchResult[]

### PullRequestProvider
Methods:
- listPRs(repo, filters?) → PR[]
- getPR(repo, prNumber) → PR (includes diff, comments, status checks)
- createPR(repo, title, body, headBranch, baseBranch) → PR
- updatePR(repo, prNumber, updates) → void
- addComment(repo, prNumber, comment) → Comment
- requestReviewers(repo, prNumber, reviewers) → void
- mergePR(repo, prNumber, strategy?) → void

## Implementation Swap Rule

When adding a new provider implementation:
1. Document it in GH-PROVIDER-{NAME}.md
2. Register it in PROVIDER-REGISTRY.md
3. Update this abstraction if the interface contract changes
4. ALL existing providers must be updated to match the new contract

## Safety Requirements (per CHK-010)
- No direct writes to main/master/production branches
- All changes go through PRs
- Deletions require separate safety review
```

### 2. GH-MCP-PROVIDER.md — MCP Implementation (`orchestration/integrations/GH-MCP-PROVIDER.md`)

```markdown
# GitHub MCP Provider

Primary implementation using GitHub MCP tools available in VS Code.

## Supported Operations via MCP
- Issues: list, get, create, update, labels
- PRs: list, get, create, comments, review, merge  
- Repositories: file read/write, branch operations, search
- Projects: board reading, card management (limited by MCP support)

## Implementation Notes
- Uses `mcp_azure_*` tool naming convention adapted for GitHub
- Handles authentication via VS Code's existing GitHub auth
- Rate limits: respect GitHub API limits, queue requests if needed
- Error handling: fall back to gh CLI when MCP endpoint unavailable

## Provider Registry Entry
{
  "name": "gh-mcp",
  "type": "primary", 
  "dependencies": ["github-vscode-extension"],
  "fallback_to": "gh-cli-fallback"
}
```

### 3. GH-CLI-FALLBACK.md — CLI Implementation (`orchestration/integrations/GH-CLI-FALLBACK.md`)

```markdown
# GitHub CLI Fallback Provider

Fallback implementation using `gh` CLI when MCP is unavailable.

## Supported Operations via gh CLI
All provider interfaces implemented as command mappings:
- Issues: `gh issue list`, `gh issue view`, `gh issue create`, etc.
- PRs: `gh pr list`, `gh pr view`, `gh pr create`, `gh pr comment`, etc.
- Repositories: `gh repo list`, `gh api`, file operations via `git` + `gh gist` for diffs

## Implementation Notes
- All commands must be wrapped in try/catch with clear error messages
- CLI output parsing (JSON mode where available)
- Authentication requires `gh auth login` before use
- Rate limits: respect GitHub API, add 20% buffer for safety

## Provider Registry Entry  
{
  "name": "gh-cli-fallback",
  "type": "fallback",
  "dependencies": ["gh-cli-installed"],
  "activation_condition": "gh auth status | grep 'Token scopes: api'"
}
```

### 4. PROVIDER-REGISTRY.md — Provider List (`orchestration/integrations/PROVIDER-REGISTRY.md`)

```markdown
# GitHub Integration Provider Registry

| Provider | Type | Priority | Status | Fallback To |
|----------|------|----------|--------|-------------|
| gh-mcp | primary | 1 | TBD | gh-cli-fallback |
| gh-cli-fallback | fallback | 2 | TBD | — |

When adding new providers:
1. Add entry to this table
2. Document in GH-PROVIDER-{NAME}.md
3. Test with CHK-010 safety checks before marking as production-ready
```

### 5. Update catalog.json

Add integrations entry for the GH abstraction layer (GH-ABSTRACTION, GH-MCP-PROVIDER, GH-CLI-FALLBACK, PROVIDER-REGISTRY).

## Acceptance Criteria

- [ ] GH-ABSTRACTION.md defines all four provider interfaces (Issue, Project, Repo, PR)
- [ ] MCP implementation documented with method-to-tool mappings
- [ ] CLI fallback documented with command mappings and auth requirements
- [ ] Provider registry exists for discoverability and swap tracking
- [ ] Error handling strategy defined (MCP → CLI fallback chain)
- [ ] Safety rules from CHK-010 are enforced at the abstraction layer, not just agent level

## Notes for Future Phases

- Agents in Phase 2-3 will reference this layer by interface contract, not implementation
- MCP provider must work with VS Code's existing GitHub auth — no additional config needed for end users
- If gh CLI is not installed (exit code 1 from `gh auth login`), user gets clear installation guidance
- This is the ONLY place in the marketplace that knows about gh CLI or MCP — agents only know interfaces
