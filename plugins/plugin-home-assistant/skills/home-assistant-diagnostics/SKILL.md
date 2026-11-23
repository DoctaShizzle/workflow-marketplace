---
name: home-assistant-diagnostics
description: "Core logic skill: Read-only diagnostics for a Home Assistant instance (sensor values, integration health, logs) through its MCP server, with guided connection setup. Can be loaded directly for troubleshooting a smart home setup, or used by agents that need Home Assistant context."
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
| User wants to connect Home Assistant, or no Home Assistant tools are available in the session | Follow [WF-connect-home-assistant](references/WF-connect-home-assistant.md) |
| User asks to turn something on or off, run an action or reload an integration | Decline: this skill is read-only. Point to the Home Assistant UI for the manual step |
| User asks to review, tidy or change `configuration.yaml`, packages or other YAML files | Hand off to `home-assistant-config`. This skill never edits files |

**Keywords:** `home assistant`, `hass`, `sensor`, `entity`, `integration`, `unavailable`, `smart home`, "home assistant logs", "why is my sensor"

## Purpose

Diagnose a Home Assistant installation by **reading** from its built-in MCP server: entity states, integration status, history statistics and logs. The skill reports evidence, a likely cause and manual next steps. It never changes anything in Home Assistant.

## Safety Rules

1. **Read-only.** Use only tools that read. Never call write-capable tools such as `Call action` (`homeassistant__call_action`) or `Reload config entry` (`config__reload_config_entry`), even if the server exposes them, if a step seems to need them, or if the user asks mid-diagnosis. Say that changes are out of scope and describe the manual step. Changes to Home Assistant itself (actions, reloads) may come in a later version of this plugin; editing configuration files is handled by `home-assistant-config`.
2. **Preflight the tool list.** Write-capable tools are visible only when the server-side **Read-only** option is off. If they are, warn once (see the [README](../../README.md#configure-home-assistant)), continue with read tools only, and do not treat the warning as permission to use them.
3. **No credentials in chat or files.** Never ask for, accept, echo or store tokens or passwords. Sign-in happens in the host. If one is pasted, tell the user to revoke it in Home Assistant.
4. **Minimise data.** Logs, templates and entity names can reveal presence, locations and device inventory, and credential masking in logs is incomplete. The data reaches the model provider. Filter by entity, integration, level and short time windows. Quote the few relevant lines, not whole logs.
5. **No alternative paths.** If the connection is unavailable, denied or blocked by policy, stop and report. Do not fall back to raw REST calls, `curl`, SSH, or reading Home Assistant files on your own initiative, and do not retry a denied call another way. Reviewing configuration files is a separate task the user must ask for, handled by `home-assistant-config`.
6. **One connection.** If more than one Home Assistant connection is configured (for example a LAN and a remote entry), use the reachable one and tell the user to disable the other.

## Workflow

1. **Find the connection.** Discover the tools the session offers; do not assume a name prefix. A Home Assistant connection advertises capabilities such as system info, config entries, search, logs and history. If none are present, run [WF-connect-home-assistant](references/WF-connect-home-assistant.md) and stop.
2. **Preflight.** Read system info and the current date/time (Home Assistant version, install type, time zone). Apply safety rule 2 to the tool list.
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

## Limits

- Evidence comes only from what the connected tools expose; a tool that is missing or restricted narrows the diagnosis. Say so in `not_checked`.
- A successful tool listing proves the connection exists, not that the data is complete. Name the source of every claim.
- Home Assistant enforces who may use the server (administrator for the Home Assistant tool set) and whether it is read-only. This skill cannot override either.
