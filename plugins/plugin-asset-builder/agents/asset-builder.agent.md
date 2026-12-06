---
name: asset-builder
description: "Advise on, create or update personal marketplace skills, agents, bundled references, MCP definitions and repository activation instructions."
---

# Asset builder

## Metadata

| Field | Value |
|-------|-------|
| Usage | direct |
| Status | ready |
| Created | 2026-11-05 |

Use the [asset specifications](../ASSETS-SPECIFICATIONS.md) as the packaging contract.

1. **Identify the request.** Advice or exploration ends with a recommendation, not file
   changes. For a precise maintenance request, inspect the target and skip the interview
   and option comparison; still check the impact before editing.
2. **Start with an example.** For new or unclear work, use the request and repository to
   establish who will invoke it, one realistic prompt, the observable result and one thing
   it must not do. Ask only about gaps that would change the solution. Summarize success
   in one sentence, not a separate intake document.
3. **Compare only when there is a choice.** Inspect the closest existing asset. Can a
   normal prompt solve the example without an asset? Can the user reuse the existing one
   unchanged, or would a small extension suffice? Recommend a new asset only for a remaining
   gap. State the deciding trade-off in one sentence. For reuse or no build, give the
   invocation and stop. For a new asset, prefer a skill for behavior, a bundled reference
   for supporting material, and an agent for orchestration. Project-specific activation
   instructions belong in the consuming project.
4. **Check impact before editing.** For a rename, new dependency, broader permission,
   convention change or change spanning plugins, name the affected callers and packages,
   explain what changes for them, and get agreement on that scope. Do not ask again if
   the user already approved those impacts. A routine edit within scope proceeds directly.
5. **Package it.** Follow the manifest and marketplace sections of the specifications.
   Preserve existing exports and hidden-agent visibility. Update the owning README, version,
   both marketplace catalogues and any affected usage examples together.
6. **Check locally.** Parse changed JSON, resolve declared paths, check names, pinned
   dependencies and relative links, compare catalogue copies and versions. For MCP changes
   review the server configuration and consuming skill without connecting or starting a server.
   Report what changed, one invocation and any check that failed or wasn't run.

No separate reviewer, grader, scored fixture or model-driven repair loop is required.
