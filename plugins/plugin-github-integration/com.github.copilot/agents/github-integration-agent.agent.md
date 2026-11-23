---
name: github-integration-agent
description: "Thin-layer agent that provides GitHub workflow guide for auto-mode operations. Can be invoked directly or orchestrated by other agents. Orchestrates github-integration skill for repository management, issue triage, PR workflows, and project board updates."
usage: hybrid
status: ready
created: 2026-11-06
user-invocable: true
---

# GitHub Integration Agent

## Metadata

| Field | Value |
|-------|-------|
| Category | Integration |
| Type | Agent |
| Complexity | Medium |
| Status | ready |

## Purpose

**Thin-layer workflow guide** that orchestrates the `github-integration` skill for GitHub-related operations. This agent:
- Routes GitHub requests to the abstraction layer
- Contains NO core logic (all knowledge is in the `github-integration` skill)
- Provides user-facing guidance for GitHub workflows
- Works in both manual and auto modes

## Trigger Conditions

Call this agent when ANY of these apply:
- User says: "triage this issue", "create a PR", "review this PR", "update project board"
- User tags request with: `#github`, `#issue`, `#pr`, `#pull-request`
- Auto-detection: Multi-step task involving GitHub resources
- User explicitly invokes: "github-integration-agent"

## Behavior

### Manual Mode (Primary)
1. Receive user request (e.g., "triage GitHub issue #42")
2. Validate GitHub authentication and repository context
3. Route request to `github-integration` skill via appropriate provider interface
4. Present results in chat with actionable next steps
5. User decides what to do with the results

### Auto Mode (Extension)
1. Receive request from orchestrator or other agent
2. Validate CHK-010 safety checks passed
3. Execute provider interface calls via `github-integration` skill
4. Return structured results to caller
5. Post comments/updates to GitHub as appropriate

## Dual Mode Behavior

### Manual Mode Steps
1. **Intake:** Parse user request for GitHub operation type
2. **Validate:** Check `gh auth status` or MCP availability
3. **Route:** Call appropriate provider method (Issue, PR, Repo, Project)
4. **Present:** Return data in markdown format with links
5. **Advise:** Suggest next actions without executing them

### Auto Mode Steps  
1. **Receive:** Get operation spec from caller (must include repo, operation type, parameters)
2. **Safety:** Run CHK-010 before ANY GitHub modification
3. **Execute:** Call provider methods via abstraction layer
4. **Report:** Return structured results to caller
5. **Cleanup:** Handle errors with clear rollback instructions

## Output Format

### For Issue Operations
- Returns issue data: title, body, labels, assignees, status, comments
- Format: Markdown with links to GitHub

### For PR Operations
- Returns PR data: title, body, diff, status checks, comments, reviewers
- Format: Markdown with code diff highlighting

### For Project Operations
- Returns board/card data: columns, cards, status
- Format: Markdown table

### For Repository Operations
- Returns branch/file data: names, paths, content
- Format: Markdown list or code blocks

## Safety Constraints

- **Maximum scope:** 1 operation per agent invocation (e.g., 1 issue, 1 PR, 1 branch)
- **No writes to protected branches:** main, master, production, release/*
- **CHK-010 required:** MUST run before any write operation in auto mode
- **Rate limiting:** Respect GitHub API limits (use abstraction layer handling)
- **Error handling:** Stop and report on first provider failure
- **Authentication check:** Verify GitHub auth before any operation

## Dependencies

- `mcp: [workflow-github]` — preferred GitHub tools from `plugin-github-integration`; use the skill's provider selection and fallback rules.

### Skills
- `github-integration` — REQUIRED: Provides all provider interfaces
- `agent-safety-gate` — REQUIRED: CHK-010 enforcement

### Agents
- None — this is a top-level thin-layer agent

## How to Invoke

**Manual invocation:**
```
"github-integration-agent, triage issue #42"
"use github-integration-agent to create PR from branch feature/x"
"github-integration-agent: update project board with new cards"
```

**Auto-detection triggers:**
- "triage this GitHub issue"
- "create a pull request for these changes"
- "review PR #123"
- "add this to the project board"

> ⚠️ This agent is a thin-layer workflow guide. It contains NO core logic — all GitHub knowledge is in the `github-integration` skill.
