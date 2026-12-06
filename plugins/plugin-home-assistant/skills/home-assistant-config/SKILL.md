---
name: home-assistant-config
description: "Author or review Home Assistant YAML scripts, automations and packages. Use for action sequencing, concurrency, template inputs, configuration layout, includes and secrets; not for running live device actions."
---

# Skill: Home Assistant Config

## Metadata

| Field | Value |
|-------|-------|
| Usage | direct |
| Status | ready |
| Created | 2026-11-23 |
| Category | Integration |
| Dependencies | home-assistant-diagnostics (optional runtime follow-up after the user deploys a change) |
| Host prerequisite | Read access to the configuration folder (workspace, git checkout or mounted share). Edits need write access. No MCP connection is required |
| KnowledgePacks | [KP-ha-yaml-structure](references/KP-ha-yaml-structure.md), [KP-ha-yaml-authoring](references/KP-ha-yaml-authoring.md), [KP-ha-scripting](references/KP-ha-scripting.md) |

For script or automation work, apply the [scripting guide](references/KP-ha-scripting.md)
alongside the configuration workflow below. Advice and review are read-only;
changing a file still requires the exact-diff approval and restore point.

### Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| User asks to review, audit, lint or tidy a Home Assistant configuration, or to check `configuration.yaml`, packages or other YAML | Audit: [WF-manage-ha-config](references/WF-manage-ha-config.md) steps 0 to 3. Includes how much sits in `configuration.yaml` and what could move into packages |
| User asks to add or change a package, automation, script, helper or template in YAML, to split or slim `configuration.yaml`, or to migrate into packages | Change: run every step of [WF-manage-ha-config](references/WF-manage-ha-config.md). New configuration goes into a package |
| User asks how or where something should be configured (best practice, packages, secrets, include directives) | Answer from the knowledge packs; no file access needed |
| User reports `Invalid config`, a duplicate key, a missing include or a failed configuration check | Audit scoped to the reported file and line; use the diagnostics skill for runtime logs |
| User asks to call an action or script for live debugging | Hand off to `home-assistant-diagnostics`; this skill does not operate the live system |
| User asks to restart or reload Home Assistant, read `secrets.yaml` values or edit `.storage/` | For deployment reloads/restarts, give the user the scoped manual step. Decline secret-value and `.storage/` access |
| User asks for live state, logs or integration health | Hand off to `home-assistant-diagnostics` |

**Keywords:** `configuration.yaml`, `packages`, `!include`, `secrets.yaml`, `automations.yaml`, `home assistant yaml`, `split configuration`, `check configuration`, "home assistant config", "invalid config"

## Purpose

Keep a Home Assistant YAML configuration correct, readable and safe to change, with hand-written configuration organised in **packages by feature** and a minimal `configuration.yaml`. The skill is **generic**: it does not assume an install type (Operating System, Container, Supervised, Core) or who maintains the files. It follows the existing style, recommends packages as the layout, applies Home Assistant's documented rules and widely used practice, and changes files only on explicit approval with a restore point and Home Assistant's own configuration check.

## Principles it applies

Details, rules and their sources are in the knowledge packs.

1. **Packages by feature are the default home for hand-written configuration, and `configuration.yaml` stays as small as possible**: a loader, `default_config`, core settings and the UI includes. This keeps concerns separate and the structure clear. New configuration goes into a package; existing feature logic in `configuration.yaml` or per-domain files is reported with a migration recommendation, and migrated one feature at a time only when the user asks. If the user prefers their current layout, say so once and follow their choice.
2. **Follow the existing style** (naming, comments, syntax generation) so changes read like the rest of the repository.
3. **One definition per entity.** Migrate by moving, in one change, never by copying.
4. **Secrets stay in `secrets.yaml`** and are referenced with `!secret`. UI-owned files and `.storage/` are left to the UI.
5. **Current syntax, defensive templates, deliberate automation `mode` and `id`**, stable `unique_id`s, device mappings isolated in one place.
6. **A static review is not validation.** Only Home Assistant's configuration check validates.

## Safety Rules

1. **Audit first; edit only after approval.** Show the exact diff and wait for explicit approval. Approval covers only the files and edits shown.
2. **Restore point before the first edit**: a clean git tree or a backup the user confirms. Without one, do not edit.
3. **Secrets.** Never view, print, copy or move values from `secrets.yaml`; list key names only with a search that prints names. When a credential is found in YAML, replace it with `!secret <name>` and let the user add the value. Never paste a credential into chat; if the user does, tell them to rotate it.
4. **Off limits.** `.storage/`, `.cloud/`, `deps/`, database and log files. UI-managed files (`automations.yaml`, `scripts.yaml`, `scenes.yaml`) only on an explicit request for that edit, with the warning that the UI can overwrite it.
5. **Smallest change that works.** Follow the repository's style, preserve comments and formatting, and list unrequested improvements as follow-ups.
6. **Never call a change valid** until Home Assistant's own configuration check has passed on it. Say `static_review: done`, `ha_config_check: not_run` otherwise.
7. **This skill changes files only; it does not operate the running system.** For a deployment after a passing configuration check, the user performs the scoped reload or restart. Never use an action or config-entry reload tool from this configuration workflow, even if an MCP connection exposes one. For a separate, bounded debugging action request, hand off to `home-assistant-diagnostics`, which has its own discovery, approval and safety gates.
8. **Stay in the configuration root** the user named. Do not search the disk for it.
9. **Minimise data.** Configuration holds coordinates, device IDs, hostnames and network layout, and file content reaches the model provider. Read only the files the task needs and quote the minimum.
10. **Do not invent options.** Check integration options against the documentation for the user's Home Assistant version. Mark anything you could not verify as `unverified`.

## Workflow

Follow [WF-manage-ha-config](references/WF-manage-ha-config.md): scope, guardrails, inventory, audit, plan, restore point, approval, apply, static verification, Home Assistant configuration check, deploy guidance, report. Review against [CHK-ha-config-review](references/CHK-ha-config-review.md).

For a change, report in this shape:

```yaml
ha_config_change:
  request: "Move the irrigation helpers, scripts and automations into a package"
  ha_version: "2026.11.1 | unknown"
  restore_point: "git commit <hash> | user-confirmed backup"
  files:
    - path: "packages/irrigation.yaml"
      action: create | edit | delete
      reason: "P-07: one cohesive package for the feature"
  validation:
    static_review: done
    ha_config_check: not_run | passed | failed | user_reported
  user_steps:
    - "Run the configuration check, then restart (a new package folder was added)"
  rollback: "git revert <hash>"
  follow_ups:
    - "A-03: quote state values in packages/heating.yaml"
```

## Limits

- Home Assistant's MCP server has no file tool. This skill works on files you can reach; it cannot read or write `/config` on a remote instance unless that folder is reachable (workspace, checkout or mounted share).
- It cannot run Home Assistant's configuration check unless Home Assistant is reachable where the command runs and the user approves. Otherwise the user runs it and shares the result.
- Behaviour and syntax follow the Home Assistant documentation for the user's version. Layout recommendations are heuristics, not rules.
- Custom integrations, blueprints from other sources and add-on or app configuration are outside the checks.
