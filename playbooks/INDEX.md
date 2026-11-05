---
description: "Phased implementation roadmap for growing the Workflow Marketplace into a dual-mode system (manual design-to-code + autonomous engineering)."
usage: hybrid
status: ready
created: 2026-11-05
---

# Playbooks Index — Implementation Roadmap

This directory contains the phased implementation roadmap for growing the Workflow Marketplace from its current design-to-code thinking framework into a dual-mode system (manual design-to-code + autonomous engineering).

## Phases (in order)

| # | Phase | Goal | Status |
|---|-------|------|--------|
| 1 | DualModeSystem | Add explicit manual/auto mode to SKILL-workflow-orchestrator.md; create safety gate checklist | **DONE** |
| 2 | IssueTriageAgent | Create AGT-issue-triage — classifies GitHub issues, estimates complexity, recommends workflows | TBD |
| 3 | ArchitectAndPlannerAgents | Create AGT-architect-and-adrs + AGT-implementation-planner — design docs, ADRs, implementation plans; adds TPL-adr template |
| 4 | GitHubIntegrationLayer | Build GH integration abstraction: Issue/Project/Repo/PR providers with MCP primary + CLI fallback | TBD |
| 5 | ImplementationAndReviewAgents | Create AGT-code-implementer + AGT-pr-reviewer + AGT-coverage-agent + AGT-consistency-auditor — code execution, review, coverage verification |
| — | MemoryLibrarian (AGT-memory-librarian) | Patch into Phase 3 — compaction must create assets (ADRs, decision logs), not summaries |
| — | ConsistencyAuditor (AGT-consistency-auditor) | Patch into Phase 5 — detect contradictions/duplication across session artifacts |
| 6 | AutonomousWorkflows | Define WF-issue-lifecycle through WF-repo-onboarding (agent chains); create AGT-project-board-manager |
| 8 | CleanupAutoModeGate | Remove non-functional gate and orphaned internal details from SKILL.md; enable auto mode | TBD |

## Phase Dependencies

```
PHASE 1 ───────────────────────────────┐
                                        ▼
                              All other phases depend on this
                                        │
                     ┌──────────────────┼──────────────────┐
                     │                  │                   │
              PHASE 2          PHASE 3 (parallel)     PHASE 4 (parallel)
              ↑ needed for    ↑ needed for           ↑ needed before
              Phase 5+        Phase 5                Phase 5+
                                        │
                                        ▼
                                   PHASE 5
                              ↑ needed for
                                  Phase 6
                                        │
                                        ▼
                                   PHASE 8
                                        │
                                        ▼
                                   PHASE 9 (last)
                                     Enable auto mode
```

## Naming Convention (Phase 9)

All artifacts use **kebab-case functional names**, NOT sequential numbers or prefixes:

| Old Name | New Name |
|----------|----------|
| AGT-010-IssueTriage | issue-triage.agent.md |
| AGT-011-Architect | architect-and-adrs.agent.md |
| AGT-012-Planner | implementation-planner.agent.md |
| AGT-013-Implementer | code-implementer.agent.md |
| AGT-014-Reviewer | pr-reviewer.agent.md |
| AGT-015-CoverageAgent | coverage-agent.agent.md |
| AGT-016-ProjectBoardAgent | project-board-manager.agent.md |
| AGT-017-MemoryLibrarian | memory-librarian.agent.md |
| AGT-018-ConsistencyAuditor | consistency-auditor.agent.md |
| TPL-015-ADR | adr.md |
| WF-002-IssueLifecycle | issue-lifecycle.md |
| WF-003-ADRLifecycle | adr-lifecycle.md |
| WF-004-DocRefactor | doc-refactor.md |
| WF-005-RepoOnboarding | repo-onboarding.md |

## How to Use These Playbooks

- Each playbook is self-contained: objectives, prerequisites, artifacts, acceptance criteria, notes
- Execute phases sequentially — validate each before starting the next
- All embedded agent specs follow `.agent.md` format per ASSETS-SPECIFICATIONS.md
- All embedded workflow specs follow `WF-{name}.md` naming convention per Phase 9
- All file names use kebab-case functional names (not sequential numbers)
- marketplace-contributor can read and execute any playbook file
