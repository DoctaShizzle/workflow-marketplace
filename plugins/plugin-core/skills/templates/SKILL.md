---
name: templates
description: "Reference skill: Provides standardized templates (ADR, issue triage, etc.) for consistent workflow documents. Load directly to access templates, or used by agents like issue-triage and memory-librarian."
---

# Skill: Templates

## Metadata

| Field | Value |
|-------|-------|
| Usage | reference |
| Status | ready |
| Created | 2026-11-06 |
| Category | Integration |
| Dependencies | [] |
| KnowledgePacks | [] |

## Purpose

Central repository for reusable templates that ensure consistent output structure across marketplace agents. These templates are referenced by agents like `issue-triage`, `architect-and-adrs`, and workflow reference files.

> ⚠️ Manual activation only — this skill is referenced by other skills/agents but not auto-detected.

## Reference Files

| Template | Used By | Purpose |
|----------|---------|---------|
| [TPL-adr](references/TPL-adr.md) | architect-and-adrs, WF-adr-lifecycle | Architecture Decision Record template |
| [TPL-design-doc](references/TPL-design-doc.md) | architect-and-adrs, design-documentation | Current design and links to decisions |
| [TPL-issue-triage-form](references/TPL-issue-triage-form.md) | issue-triage, WF-issue-lifecycle | Issue triage form template |

## Trigger Conditions

> ⚠️ Manual activation only — this skill is referenced by other skills/agents but not auto-detected.

**Keywords:** `template`, `TPL`, `ADR`, `triage form`
