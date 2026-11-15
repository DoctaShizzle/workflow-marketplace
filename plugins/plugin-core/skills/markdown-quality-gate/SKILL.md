---
name: markdown-quality-gate
description: "Core logic skill: Lints and safely fixes only Markdown files touched by the current workflow, then verifies and reports exact diagnostics. Can be loaded directly for documentation quality checks, or orchestrated by agents like design-studio and issue-triage."
---

# Skill: Markdown Quality Gate

## Metadata

| Field | Value |
|-------|-------|
| Usage | hybrid |
| Status | ready |
| Created | 2026-11-15 |
| Category | Harness |
| Dependencies | [] |
| KnowledgePacks | [] |

### Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| Current workflow creates, edits, or saves one or more Markdown files | Run the scoped lint/fix/recheck gate before final handoff |
| A plugin-core workflow reaches completion after touching Markdown files | Validate only those files and report status and scope |
| No usable Markdown linter is configured in the project | Use the focused no-dependency fallback and report its limitation |

**Keywords:** `markdown lint`, `markdown quality`, `markdown fix`, `markdown validation`, `MD036`, `MD032`

## Purpose

Provide a required, repeatable final quality gate for Markdown files created or edited by the current workflow. The gate uses the target project's existing Markdown linter when possible, applies its supported autofixes, reruns validation, and reports exact remaining diagnostics. It never silently skips validation or claims success while diagnostics remain.

## Workflow

### 1. Establish the Exact Markdown Scope

1. Use the current workflow's explicit created/edited-file list. Include Markdown paths with `.md`, `.markdown`, `.mdx`, or another Markdown extension recognized by the project.
2. Do not lint files that were only read, unrelated files, or every Markdown file in the repository. Do not treat Markdown returned only in chat as a touched file.
3. If using version control to help identify changes, compare against the state recorded at the start of the workflow and exclude all pre-existing work. Include newly created, untracked files from the workflow's explicit list.
4. Pass only the exact, existing Markdown paths in scope to the linter. List deleted Markdown paths separately as touched but not lintable.
5. If no Markdown files were touched, report `NOT APPLICABLE` with `Touched Markdown files: none`; do not run a repository-wide lint command.

### 2. Find and Use the Project's Configured Linter

1. In the target project, inspect its Markdown-lint configuration, documented lint command, task runner, package scripts, and already-installed local Markdown-linter executable.
2. Prefer the project's documented command when it accepts explicit file paths. Otherwise, use the already-installed linter executable with the project's configuration and the exact scoped paths.
3. Do not run a command that silently expands to the entire repository when the gate can instead pass the scoped paths. Do not download tools, invoke an installer, add dependencies, or change lint configuration.
4. A linter is usable only if the existing command can validate the scoped files. If configuration or an executable command is missing, broken, or cannot accept a safe scoped invocation, use the fallback below.

### 3. Autofix, Then Validate Again

1. Run the configured linter's supported autofix mode on the exact scoped Markdown paths so all available autofixable rules are applied; do not select only a subset of fixes.
2. Explicitly include `MD032` / `blanks-around-lists` and `MD036` / `no-emphasis-as-heading` in the fix/check where the configured linter supports them. Do not change project configuration to enable rules. If a rule's fix is semantically ambiguous, review the result and resolve it manually only when intent is clear.
3. For each of these rules that the linter does not check or cannot autofix (including when disabled by project configuration), perform a focused manual check. For `MD036`, replace emphasis-only text used as a heading with an appropriate heading only when intent is clear; preserve emphasis that is not a heading. For `MD032`, add missing blank lines around list blocks when safe.
4. After autofixes and any safe manual fixes, rerun validation without autofix on the same exact path list. If manual fixes follow the linter run, rerun the linter again after those fixes.
5. Capture every remaining diagnostic exactly, including file path, line/column when available, rule ID, and message. Do not paraphrase findings or claim a clean result if any remain.

Common command shapes, only when these executables are already installed and match the project's setup:

```text
markdownlint-cli2 --fix path/to/touched-file.md
markdownlint --fix path/to/touched-file.md
```

Use the project's actual command and option ordering; these examples are not a reason to install either tool.

### 4. No-Dependency Fallback

When no usable configured linter command exists:

1. Review only the exact Markdown paths in scope.
2. Manually check at least:

   - `MD036` / `no-emphasis-as-heading`: identify a paragraph consisting only of emphasized text that is functioning as a heading. Convert it to the correct heading when the intended hierarchy is clear; do not change legitimate emphasized prose.
   - `MD032` / `blanks-around-lists`: ensure each top-level or nested list block has a blank line before and after it where required, including boundaries next to paragraphs or headings.

3. Fix safe findings, then recheck the same scoped files for both rules. Record any unresolved finding with its exact path, line, rule, and description.
4. If the scoped files cannot be fully inspected, safely fixed, or rechecked, report `BLOCKED` and explain why.
5. If both focused checks complete with no remaining findings, report `LIMITED` and explicitly state that comprehensive Markdown lint is unavailable. Do not imply that the fallback is equivalent to a full linter.

## Required Report

Always report:

- **Status:** `PASS`, `LIMITED`, `FAIL`, `BLOCKED`, or `NOT APPLICABLE`.
- **Touched Markdown files:** exact paths, or `none`.
- **Validation:** configured command and autofix/recheck result, or the focused fallback checks.
- **Remaining diagnostics:** exact findings, or `none`.
- **Limitation:** state why comprehensive lint was unavailable or a rule could not be autofixed; use `none` when there is no limitation.

Use these status meanings:

| Status | Meaning |
|--------|---------|
| `PASS` | Configured linter and supported fixes ran on the scoped files, validation was rerun, and no diagnostics remain |
| `LIMITED` | No usable linter was available; the focused fallback completed cleanly, but comprehensive lint is unavailable |
| `FAIL` | One or more exact diagnostics remain after fixes and revalidation |
| `BLOCKED` | Scope, fixes, or revalidation could not be completed; explain the blocker and do not claim success |
| `NOT APPLICABLE` | No Markdown files were touched by the current workflow |
