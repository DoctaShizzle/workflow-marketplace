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
| 2 | IssueTriageAgent | Create issue-triage — classifies GitHub issues, estimates complexity, recommends workflows | **DONE** |
| 3 | ArchitectAndPlannerAgents | Create architect-and-adrs + implementation-planner — design docs, ADRs, implementation plans; adds TPL-adr template | **DONE** |
| 4 | GitHubIntegrationLayer | Build GH integration abstraction: Issue/Project/Repo/PR providers with MCP primary + CLI fallback | TBD |
| 5 | ImplementationAndReviewAgents | Create code-implementer + pr-reviewer + coverage-agent + consistency-auditor — code execution, review, coverage verification |
| — | MemoryLibrarian (memory-librarian) | Patch into Phase 3 — compaction must create assets (ADRs, decision logs), not summaries |
| — | ConsistencyAuditor (consistency-auditor) | Patch into Phase 5 — detect contradictions/duplication across session artifacts |
| 6 | AutonomousWorkflows | Define WF-issue-lifecycle through WF-repo-onboarding (agent chains); create project-board-manager |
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
| issue-triage-IssueTriage | issue-triage.agent.md |
| architect-and-adrs-Architect | architect-and-adrs.agent.md |
| implementation-planner-Planner | implementation-planner.agent.md |
| code-implementer-Implementer | code-implementer.agent.md |
| pr-reviewer-Reviewer | pr-reviewer.agent.md |
| coverage-agent-CoverageAgent | coverage-agent.agent.md |
| project-board-manager-ProjectBoardAgent | project-board-manager.agent.md |
| memory-librarian-MemoryLibrarian | memory-librarian.agent.md |
| consistency-auditor-ConsistencyAuditor | consistency-auditor.agent.md |
| adr-ADR | adr.md |
| issue-lifecycle-IssueLifecycle | issue-lifecycle.md |
| adr-lifecycle-ADRLifecycle | adr-lifecycle.md |
| doc-refactor-DocRefactor | doc-refactor.md |
| repo-onboarding-RepoOnboarding | repo-onboarding.md |

## How to Use These Playbooks

- Each playbook is self-contained: objectives, prerequisites, artifacts, acceptance criteria, notes
- Execute phases sequentially — validate each before starting the next
- All embedded agent specs follow `.agent.md` format per ASSETS-SPECIFICATIONS.md
- All embedded workflow specs follow `WF-{name}.md` naming convention per Phase 9
- All file names use kebab-case functional names (not sequential numbers)
- marketplace-contributor can read and execute any playbook file
