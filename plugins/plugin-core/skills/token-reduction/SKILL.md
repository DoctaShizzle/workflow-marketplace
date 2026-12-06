---
name: token-reduction
description: "Shorten a handoff, technical answer or progress report while preserving the facts needed to act. Use for requests for concise output or lower token use."
---

# Skill: Token Reduction

## Metadata

| Field | Value |
|-------|-------|
| Usage | hybrid | ready | 2026-12-06 | Constraints | [] | [] |

### Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| Request for a shorter response, handoff or report | Compress prose while preserving the output contract |

## Procedure

Identify the reader's next decision. Lead with the answer, then keep only evidence,
exceptions and next steps that could change that decision. Remove repeated context,
empty headings and narration of routine steps before shortening individual sentences.

Treat exact output formats, command arguments, identifiers, units, negations and
uncertainty as constraints. Never abbreviate executable snippets into broken examples.
For a strict JSON or code-only request, return that format without commentary.
If a length limit conflicts with a required detail, flag the conflict rather than
silently dropping the detail. Do not claim measured savings without a measurement.

Example: "The migration ran and finished. We tested it locally. Staging has not
been checked yet." becomes "Migration passed locally; staging is untested."
