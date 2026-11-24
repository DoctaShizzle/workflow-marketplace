# WF: Manage Home Assistant Configuration

Workflow for auditing and changing Home Assistant YAML safely. It works on any install type (Operating System, Container, Supervised, Core) and any way of reaching the files: a workspace folder, a git checkout, or a mounted share. This file-management workflow does not operate the running system; after deployment, the user performs the scoped reload or restart.

Pick a mode first. **Audit** (steps 0 to 3) needs no approval. **Change** and **Migrate** (a change that moves configuration, for example into packages) run every step.

## 0. Scope

1. Ask what the user wants: audit, a specific change, or a layout migration.
2. Ask for the **configuration root**: the folder that contains `configuration.yaml`. Do not search the disk for it.
3. Learn the Home Assistant version and install type if known: `.HA_VERSION` in the root, the user, or system info through the diagnostics skill if a connection exists. If unknown, say version-specific advice is unverified.

## 1. Guardrails

- Confirm `configuration.yaml` exists in the root. If not, stop and ask.
- Stay inside the root. Do not open `.storage/`, `.cloud/`, `deps/`, database or log files.
- **Do not view `secrets.yaml`.** To list the key names, use a search that prints only names (an only-matching pattern for `^[A-Za-z0-9_]+:`). Values are never read, shown or copied.
- Read git state with read-only commands only (`git status`, `git log`, `git diff`).

## 2. Inventory

1. Read `configuration.yaml`. Follow every `!include*` and the packages loader to build the map of loaded files.
2. Classify each file: loader and core, UI-managed (`automations.yaml`, `scripts.yaml`, `scenes.yaml`), hand-written domain file, package, blueprint, dashboard, other. Note files that nothing loads.
3. Detect the repository's conventions. For **style** (naming, comments, syntax generation) follow them. For **layout**, measure what sits in `configuration.yaml` and which feature logic could move into packages, and report it; packages are the recommended target ([KP-ha-yaml-structure](KP-ha-yaml-structure.md), sections 4 and 9). Report mixed or missing conventions instead of silently picking one.
4. Read in bounded chunks of about five files, `configuration.yaml` first. Use search for cross-file checks (duplicate keys, `unique_id` and `id` collisions, `!secret` names) rather than reading everything.

## 3. Audit

Run [CHK-ha-config-review](CHK-ha-config-review.md) and report in its output shape. Recommend improvements by severity with the check ID. **In audit mode, stop here.** Offer the change workflow; do not start it.

## 4. Plan the change

State the smallest change that satisfies the request. **New hand-written configuration goes into a package by default**, named after the feature, with `configuration.yaml` left unchanged apart from the packages loader if it is missing. Propose the package name and contents. If the user prefers the existing layout, say once that packages keep `configuration.yaml` small and concerns separate, then follow their choice.

- Files to **create, edit or delete**, with the reason and the check ID each fixes.
- For a migration into packages: one feature at a time. In the **same** change, remove each old definition that you move, so nothing is defined twice (CHK P-03, P-06). Keep the loader inside the existing `homeassistant:` key. Run the configuration check after each feature.
- Side effects: entity IDs that change (history and dashboards follow IDs), UI-side references the user must update, and whether the user needs a reload or a restart ([KP-ha-yaml-structure](KP-ha-yaml-structure.md), section 8).
- Reject scope creep. Unrequested reformatting, renames and syntax upgrades are listed as follow-ups, not included.

## 5. Restore point

Require one before the first edit:

- A git repository with a clean tree (or the pre-change state committed), **or**
- A Home Assistant backup or full copy that the **user confirms** exists (for example a backup from *Settings → System → Backups*, or `ha backups new` on Home Assistant OS).

If neither exists, stop and explain. Do not edit.

## 6. Approval gate

Show the exact changes (a diff, or the full text of each new file) and ask for explicit approval. Approval covers only the listed files and edits. Any further file, or any change beyond the shown diff, needs new approval.

## 7. Apply

- Make minimal edits and preserve comments, ordering and formatting of everything you do not change.
- Follow the repository's convention; where none exists follow [KP-ha-yaml-authoring](KP-ha-yaml-authoring.md).
- **Moving a credential:** replace the value in YAML with `!secret <name>` and tell the user to add `<name>: <value>` to `secrets.yaml` themselves. Do not copy the value anywhere or write it into `secrets.yaml`. A new `secrets.yaml.example` may hold placeholders only.
- Do not edit UI-managed files or `.storage/` unless the user explicitly asks for that exact edit and accepts that the UI can overwrite it.

## 8. Static verification

Re-read every changed file, then check: all includes resolve, no duplicate keys, no tabs, `!secret` names exist, `id` and `unique_id` values are unique, the relevant CHK items pass. Report `static_review: done`. **This is not proof that Home Assistant accepts the configuration.**

## 9. Home Assistant configuration check

Only Home Assistant can validate its own configuration. Offer the options that fit the install type; the user chooses.

| Where Home Assistant runs | Check |
|---------------------------|-------|
| Any, in the UI | *Settings → Tools → YAML → Check configuration* |
| Operating System or Supervised, in the CLI | `ha core check` |
| Container | `docker exec homeassistant python -m homeassistant --script check_config --config /config` (adjust the container name) |
| Core in a virtual environment | `python -m homeassistant --script check_config --config <config dir>` |

If the files are only a checkout on another machine, the user must deploy them (or a copy) to Home Assistant and run the check there. A throwaway container of the **same Home Assistant version** can check a **copy** of the folder, but only with the user's approval: it pulls an image and may download integration requirements. Build the copy without `secrets.yaml`, `.storage/` and the database, and give it a placeholder `secrets.yaml` that contains the key names with dummy values. Custom integrations are missing from such a copy; report unrelated errors as such.

Run a command only after the user approves it and only where it is clearly safe. Otherwise the user runs it and pastes the output; errors carry file and line. If the check fails, fix the cause within the approved scope or ask. Record the result as `ha_config_check`. **Never report the change as valid before a passing check.**

## 10. Deploy

Tell the user what to do, using the guidance in KP-ha-yaml-structure section 8: reload which domain, or restart. The user performs this deployment step. This workflow never performs a reload/restart or uses an action/config-entry reload tool. A separate live debugging request belongs to `home-assistant-diagnostics`, whose approval and safety rules apply.

If the diagnostics connection exists, offer a read-first follow-up after the user deploys: look for new errors and warnings in the system log, and confirm the new entities exist and are not `unavailable`. Any action or script test is a separate request and requires the diagnostics skill's explicit bounded-plan approval.

## 11. Report

Summarise what changed, the validation status (`static_review`, `ha_config_check`), what the user still has to do (move secrets, reload or restart, update dashboards), and how to roll back (revert the commit, or restore the backup).

## Stop conditions

Stop and ask when: the root is unknown or is not a Home Assistant configuration; no restore point exists; approval is missing; the request needs reading or moving a secret value; the check fails and the fix is outside the approved scope; or the request is to operate the running system rather than change files.
