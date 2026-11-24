---
name: home-assistant-diagnostics
description: "Core logic skill: Read-first diagnostics for a Home Assistant instance through its MCP server, with approval-gated action debugging and guided connection setup. Can be loaded directly for troubleshooting a smart home setup, or used by agents that need Home Assistant context."
---

# Skill: Home Assistant Diagnostics

## Metadata

| Field | Value |
|-------|-------|
| Usage | direct |
| Status | ready |
| Created | 2026-11-23 |
| Category | Integration |
| Dependencies | agent-safety-gate (optional, for the CHK-mcp-server review before registering the connection), home-assistant-config (optional, for configuration file review) |
| Host prerequisite | A Home Assistant MCP connection registered by the operator. The endpoint is per-install, so this plugin packages no server definition. See [WF-connect-home-assistant](references/WF-connect-home-assistant.md) |
| KnowledgePacks | [] |

### Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| User asks why a sensor or entity is `unavailable`, `unknown`, stale or reporting odd values | Run the diagnostic workflow below |
| User asks about failing integrations, errors or warnings in Home Assistant, or overall health | Run the diagnostic workflow below |
| User asks to run an action or script as part of debugging | Discover the provider's actual tools and follow the approval-gated action workflow below |
| User wants to connect Home Assistant, or no Home Assistant tools are available in the session | Follow [WF-connect-home-assistant](references/WF-connect-home-assistant.md) |
| User asks to turn something on or off outside a bounded debugging plan, or to reload/restart Home Assistant | Do not act; for deployment reloads/restarts, give the user the scoped manual step |
| User asks to review, tidy or change `configuration.yaml`, packages or other YAML files | Hand off to `home-assistant-config`. This skill never edits files |

**Keywords:** `home assistant`, `hass`, `sensor`, `entity`, `integration`, `unavailable`, `smart home`, "home assistant logs", "why is my sensor"

## Purpose

Diagnose a Home Assistant installation read-first through its built-in MCP server: entity states, integration status, history statistics and logs. When action execution is actually exposed and a bounded debugging call is justified, the skill can use it only after informed approval of the exact call and its expected effects. It reports evidence, a likely cause, actions taken and any remaining manual steps.

## Safety Rules

1. **Read first; discover capabilities, never infer them.** Inspect the connected provider's actual tool list and schemas before use. Do not assume tool names. A search/catalog tool (including one that searches actions) only discovers actions; it does not prove that an invocation tool exists or that the connected account/server permits it. Use an action or script only if an actual invocation tool is exposed, its schema and effects are understood, and every safety gate below passes. If not, stop at read-only diagnosis and report the limitation. Do not claim that a role or a server setting guarantees read-only behavior or action support.
2. **No credentials in chat or files.** Never ask for, accept, echo or store tokens or passwords. Sign-in happens in the host. If one is pasted, tell the user to revoke it in Home Assistant.
3. **Minimise data.** Logs, templates and entity names can reveal presence, locations and device inventory, and credential masking in logs is incomplete. The data reaches the model provider. Filter by entity, integration, level and short time windows. Quote the few relevant lines, not whole logs.
4. **No alternative paths.** If the connection is unavailable, denied or blocked by policy, stop and report. Do not fall back to raw REST calls, `curl`, SSH, or reading Home Assistant files on your own initiative, and do not retry a denied call another way. Reviewing configuration files is a separate task the user must ask for, handled by `home-assistant-config`.
5. **One connection.** If more than one Home Assistant connection is configured (for example a LAN and a remote entry), use the reachable one and tell the user to disable the other.
6. **Approval before state changes.** Before invoking a script or automation, inspect its contents and relevant dependencies, or obtain them from the user. For other actions, inspect the provider documentation, tool schema and target metadata. Explain unknown or unbounded effects and do not invoke while they remain unknown. Present the exact provider tool, action/script, target, parameters, expected side effects and any planned restoration calls. Wait for explicit, informed approval. One approval may cover a bounded plan only when every call, target, parameter, expected effect and restoration step is enumerated; no blanket or implied approval. Approval does not override safety rules.
7. **Physical and safety limits.** Take particular care with physical effects. Never run a call with dangerous or materially unbounded physical consequences (for example, unsafe operation of locks/doors, alarms, fire or heat sources, medical equipment or vehicles), or one that disables, bypasses or weakens a safety protection. If the risk cannot be confidently bounded, do not execute; explain the concern and offer safe read-only checks or a user-performed step.
8. **Baseline, single execution, evidence.** Before an approved state change, capture the relevant target state and available execution/history/log baseline. Execute only the approved call, once. Never duplicate or retry a call whose completion is uncertain; inspect the returned result, execution evidence, state and relevant logs instead. Restore temporary changes only with restoration calls explicitly included in the approved plan, then verify the restored state. Report any incomplete or unverifiable restoration explicitly.

## Workflow

1. **Find the connection.** Discover the tools the session offers; do not assume a name prefix or specific action-tool name. A Home Assistant connection may offer system info, config entries, search, logs and history. If none are present, run [WF-connect-home-assistant](references/WF-connect-home-assistant.md) and stop.
2. **Preflight.** Read system info and the current date/time (Home Assistant version, install type, time zone). Record which relevant read, action-discovery and invocation tools are actually exposed, and inspect their schemas. Do not infer invocation capability from search results.
3. **Scope the question.** Resolve names to entity IDs, devices or areas with the search tool instead of guessing IDs. Fix the time window and time zone.
4. **Gather evidence, cheapest first.** Stop as soon as the cause is clear.
   1. Current state and attributes of the specific entities (template rendering reads state), including `last_changed`, `last_updated`, `unavailable`/`unknown` and the device or integration they belong to.
   2. Integration status: config entries filtered by integration or by failed/not-loaded status, including the reported reason.
   3. History for the window. This returns **statistics** (mean/min/max per period), not individual state changes, and only for entities that have statistics.
   4. Recent errors and warnings from the system log, filtered by integration and level.
   5. Full logs only when still needed, for a narrow window. The tool differs by install type: Supervisor installs read Core, Supervisor, OS and app logs; Container installs read only the Core log file and have no log tool when the file is disabled.
5. **Interpret.** Keep observed facts separate from hypotheses. Check the usual suspects: integration failed to set up, device offline or unreachable, stale `last_updated`, entity renamed or disabled, missing state class so no statistics, time zone mismatch.
6. **Report** in this shape and end with manual steps in the Home Assistant UI (for example **Settings → Devices & services**, reload or re-authenticate there). If the cause points at YAML configuration (a duplicate key, a bad include, an invalid option), offer a review with `home-assistant-config`:

```yaml
ha_diagnostic_report:
  question: "Why is sensor.living_room_temperature unavailable?"
  connection: "<server name as shown by the host>"
  ha_version: "2026.11.1"
  evidence:
    - source: "config entries"
      finding: "Integration X failed to set up: <reason>"
  assessment: "Most likely cause, with confidence (high | medium | low)"
  next_manual_steps:
    - "Settings → Devices & services → X → Reconfigure"
  not_checked:
    - "Entity has no state class, so no history statistics"
```

### Approval-gated action debugging

Use this only when read-only evidence is insufficient and the user wants a bounded live test.

1. Identify the exact invocation tool from provider discovery and inspect its schema. Confirm the selected action or script is actually available; an action-search result alone is not callable capability.
2. Inspect the requested script and any scripts/automations it invokes, plus relevant conditions or dependencies. If contents are not safely accessible, ask the user to provide the relevant content or stop with effects marked unknown. Never infer a script's effects from its name.
3. Capture the target's current state and relevant log/history/execution baseline. If the baseline or target is unclear, stop and ask.
4. Propose a bounded plan that enumerates, for each call: exact tool and action/script, target, every parameter, expected state and side effects, and any exact restoration call and its expected effects. Explain physical effects and any uncertainty. Obtain explicit approval of that plan before execution.
5. Reject dangerous or unbounded physical effects and any call that disables or weakens a safety protection, even if requested or included in an approved plan. If the call would be outside the plan, obtain new approval; never treat earlier approval as blanket consent.
6. Execute approved calls once, in order. Check each returned result and available execution, target-state, history and log evidence. Do not retry or duplicate an uncertain call; investigate its outcome with reads and report uncertainty.
7. Restore temporary state only using the exact restoration calls approved in advance. Verify the resulting state and report restoration as complete, incomplete, or unverifiable. Do not improvise compensating actions.
8. Report every call actually made, the approval scope, baseline and verification evidence, remaining uncertainty, and any incomplete restoration. If invocation is unavailable or denied, stop without using another connection or transport.

## Limits

- Evidence comes only from what the connected tools expose; a tool that is missing or restricted narrows the diagnosis. Say so in `not_checked`.
- A successful tool listing proves the connection exists, not that the data is complete. Name the source of every claim.
- Available tools and access depend on the Home Assistant version, server configuration, account and host. Do not assume a particular role supports action execution, or that a read-only setting hides every write-capable tool. Follow the actual provider documentation and discovered schema; approval and safety limits still apply.
