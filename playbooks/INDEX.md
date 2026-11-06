---
description: "Phased implementation roadmap for growing the Workflow Marketplace into a dual-mode system (skills as core logic, thin agents for cloud workflows, hidden subagents for local)."
usage: hybrid
status: ready
created: 2026-11-05
---

# Playbooks Index — Implementation Roadmap

This directory contains the phased implementation roadmap for the Workflow Marketplace architecture where **skills are the core logic/knowledge layer**, working identically in both local and cloud modes.

**Architecture Principles:**
1. **Skill = knowledge** — self-contained, auto-detected, environment-agnostic
2. **Thin-layer agent = workflow guide** — only created when a workflow needs explicit orchestration; contains no core logic, routes to skills
3. **Local subagent = hidden procedure wrapper** — pins skills for local LLMs that cannot auto-detect reliably; marked `usage: orchestrated` + `user-invocable: false`
4. **Cloud mode** = default agent + auto-detected skills + optional thin-layer agents (github-integration)
5. **Local mode** = local-orchestrator + skills + hidden subagents that pin skills

## Phases (in order)

| # | Phase | Goal | Status |
|---|-------|------|--------|
| A | Hygiene: make docs match reality | Fix version sync, remove phantom plugins, fix wrong paths, frontmatter audit | **IN PROGRESS** |
| B | Finish asset-builder rename | marketplace-contributor → asset-builder across all files | **IN PROGRESS** |
| C | Environment split | main-orchestrator → local-orchestrator, scope to local mode | **IN PROGRESS** |
| D | Deduplicate: one canonical home per knowledge | Convert agents into skills or thin wrappers, ensure skills hold all knowledge | **IN PROGRESS** |
| E | Docs final pass | Update README, USAGE-GUIDE, AGENTS, CONTRIBUTING, playbooks | **IN PROGRESS** |
| F | Verification | Run full verification checklist | TBD |
| 4 | GitHubIntegrationLayer | Build GH integration abstraction: Issue/Project/Repo/PR providers with MCP primary + CLI fallback; **one thin agent**: github-integration-agent + skills | TBD |
| 5 | ImplementationAndReviewAgents | Create code-implementer (hidden subagent pinning diff-based-edit + phased-planning), pr-reviewer (hidden subagent pinning design-readiness-gate + consistency-check), requirements-coverage skill | TBD |
| 6 | AutonomousWorkflows | Define WF-issue-lifecycle through WF-repo-onboarding as reference files; folded into github-integration-agent; no separate project-board-manager agent | TBD |
| 8 | CleanupAutoModeGate | Remove NON-FUNCTIONAL block, path fixes (already handled in Phase A3/D2) | TBD |

## Phase Dependencies

```
PHASE A ──► B ──► C ──► D ──► E ──► F
                    │
                    ▼
               PHASE 4 ──► 5 ──► 6
                    │
                    ▼
               PHASE 8 (final cleanup)
```

**Note:** Phases A-F must be completed sequentially to fix all drift before proceeding with new feature development (Phases 4-6, 8).

## Asset Classification (Post-Dedup)

### plugin-core — Cloud + Local Compatible

| Asset | Type | Visibility | Skill Pinning |
|-------|------|------------|---------------|
| bounded-context | Skill | Auto-detected | - |
| checkpoint-pattern | Skill | Auto-detected | - |
| chunking-strategy | Skill | Auto-detected | - |
| consistency-check | Skill | Auto-detected | - |
| design-readiness-gate | Skill | Auto-detected | - |
| diff-based-edit | Skill | Auto-detected | - |
| phased-planning | Skill | Auto-detected | - |
| requirements-coverage | Skill | Auto-detected | - |
| architect-and-adrs | Agent | Visible (thin-layer) | - |
| implementation-planner | Agent | Visible (thin-layer) | - |
| issue-triage | Agent | Visible (thin-layer) | - |

### plugin-local — Local Mode Only

| Asset | Type | Visibility | Skill Pinning |
|-------|------|------------|---------------|
| local-orchestrator | Skill | Hybrid (local only) | - |
| chunk-processor | Agent | Hidden (orchestrated) | chunking-strategy |
| phased-planner | Agent | Hidden (orchestrated) | phased-planning |
| context-preservation | Agent | Hidden (orchestrated) | checkpoint-pattern |
| memory-librarian | Agent | Hidden (orchestrated) | checkpoint-pattern |
| design-chunker | Agent | Hidden (orchestrated) | chunking-strategy |
| refining-gate | Agent | Hidden (orchestrated) | design-readiness-gate |
| incremental-refactorer | Agent | Hidden (orchestrated) | diff-based-edit |

### Planned Additions (Phases 4-6)

| Asset | Type | Visibility | Skill Pinning |
|-------|------|------------|---------------|
| github-integration | Skill | Auto-detected | - |
| github-integration-agent | Agent | Visible (thin-layer) | github-integration |
| code-implementer | Agent | Hidden (orchestrated) | diff-based-edit, phased-planning |
| pr-reviewer | Agent | Hidden (orchestrated) | design-readiness-gate, consistency-check |
| WF-issue-lifecycle | Reference | Bundled in skill | - |
| WF-adr-lifecycle | Reference | Bundled in skill | - |
| WF-doc-refactor | Reference | Bundled in skill | - |
| WF-repo-onboarding | Reference | Bundled in skill | - |

## Naming Convention

All artifacts use **kebab-case functional names**:

| Type | Pattern | Example |
|------|---------|---------|
| Agent | `{functional-name}.agent.md` | github-integration-agent.agent.md |
| Skill | `skills/{skill-name}/SKILL.md` | skills/github-integration/SKILL.md |
| Reference | `skills/{skill-name}/references/{name}.md` | skills/github-integration/references/WF-issue-lifecycle.md |
| Checklist | `skills/{skill-name}/references/CHK-{name}.md` | skills/agent-safety-gate/references/CHK-010.md |
| Knowledge Pack | `skills/{skill-name}/references/KP-{name}.md` | skills/local-orchestrator/references/KP-001.md |
| Template | `skills/{skill-name}/references/TPL-{name}.md` | skills/architect-and-adrs/references/TPL-adr.md |

## How to Use These Playbooks

- Each playbook is self-contained: objectives, prerequisites, artifacts, acceptance criteria, notes
- Execute phases sequentially — validate each before starting the next
- All embedded agent specs follow `.agent.md` format per ASSETS-SPECIFICATIONS.md
- All skills follow SKILL.md format with machine-parseable Trigger Conditions tables
- asset-builder can read and execute any playbook file
- **HYGIENE FIRST:** Complete Phases A-F before starting Phase 4
