# Plugin: Home Assistant

**ID:** `plugin-home-assistant`  
**Version:** 1.0.2
**Status:** Ready ✅ (the MCP connection is not yet verified against a live Home Assistant instance, see [Known limitations](#known-limitations))

## Purpose

Two generic skills for a Home Assistant installation:

- **`home-assistant-diagnostics`**: read-first diagnostics through Home Assistant's own [MCP server](https://www.home-assistant.io/integrations/mcp_server/): why a sensor is `unavailable`, which integration failed to set up, what the logs say. It can also run a bounded action or script test when the provider actually exposes the needed invocation tool, after reviewing effects and receiving explicit approval for the exact call and expected side effects.
- **`home-assistant-config`**: audit and safely manage the YAML configuration (`configuration.yaml`, includes, **packages**, secrets). It steers toward packages grouped by feature and a minimal `configuration.yaml`, and works on any install type. It changes files only with your approval, a restore point and Home Assistant's own configuration check. It needs no MCP connection.

## When to Install

Install it when you want an agent to inspect your Home Assistant, review or restructure its YAML, or both. Diagnostics needs a host with Streamable HTTP MCP support, such as Copilot CLI or VS Code with the Copilot harness. Configuration management needs only access to the configuration folder. Optionally install `plugin-safety-gates` for the MCP server review checklist.

## Configuration management

`home-assistant-config` is deliberately generic: it assumes no install type, layout or maintainer. Home Assistant's MCP server has no file tool, so the skill works on files it can reach: a workspace folder, a git checkout of your configuration, or a mounted share (for example Samba or the Studio Code Server app). Point it at the folder that holds `configuration.yaml`.

### What it does

For scripts and automations, the [scripting guide](skills/home-assistant-config/references/KP-ha-scripting.md)
covers feature packages, grouped installation inputs, shared device logic, unavailable inputs, overlapping runs and restart recovery.
Try: “Review this automation for two identical triggers followed by a restart.
Tell me which actions would run; don't change the files.”


- **Audit** (read-only): checks structure, includes, packages, secrets, automations, scripts, templates and helpers against [CHK-ha-config-review](skills/home-assistant-config/references/CHK-ha-config-review.md) and reports findings by severity, including how much sits in `configuration.yaml` that could move into packages.
- **Change**: proposes the smallest diff, and applies it only after you approve the exact edits. New hand-written configuration goes into a package named after the feature; migration of existing configuration happens one feature at a time and only when you ask.
- **Validate**: a static review always; Home Assistant's own check (*Settings → Tools → YAML → Check configuration*, `ha core check`, or the container command) before anything counts as valid.

**Good practice it applies:** packages by feature with `!include_dir_named`; a loader nested in the single `homeassistant:` key; `configuration.yaml` reduced to `default_config`, core settings, the packages loader and the UI includes; one definition per entity; `!secret` for credentials; UI-owned files left alone; current automation syntax with `id` and a deliberate `mode`; defensive templates with `unique_id`; device mappings in one place. See [KP-ha-yaml-structure](skills/home-assistant-config/references/KP-ha-yaml-structure.md) and [KP-ha-yaml-authoring](skills/home-assistant-config/references/KP-ha-yaml-authoring.md).

### Before you let it edit


1. Keep the configuration folder in git, or take a Home Assistant backup first. Without a restore point the skill will not edit.
2. Keep `secrets.yaml` out of git. The skill never views its values; it lists key names only.
3. Run the configuration check yourself, or approve a command, after each change. The skill cannot reload or restart Home Assistant; you do that.

## Why no `.mcp.json`

Every Home Assistant installation has its own address (`http://homeassistant.local:8123`, a Nabu Casa or reverse-proxy URL, a VPN name). A shared endpoint would point users at the wrong installation, so register **your own** connection once. The skill walks you through it ([WF-connect-home-assistant](skills/home-assistant-diagnostics/references/WF-connect-home-assistant.md)). The connection is a host prerequisite, not a packaged server.

## Configure Home Assistant

1. **Check that the MCP server is enabled.** Open *Settings → System → AI*. If the **Model Context Protocol** card shows an **Enable** button, select it. If the card is missing, update Home Assistant: this page follows the documentation for Home Assistant 2026.11. You can also use *Settings → Devices & services → Add Integration → Model Context Protocol*.
2. **Choose the minimum access needed.** Use read-only access for read-only diagnosis. If you need action debugging, grant only the least privilege supported by your Home Assistant version and provider, and only after reviewing their current permission behavior. Do not assume a role or Read-only setting guarantees that write-capable tools are hidden or that action execution is supported; inspect the actual connected tool list and schemas. The agent still must not invoke a state-changing action or script without explicit approval of the exact bounded plan.
3. **Keep the Home Assistant tool set.** Logs, history and all-entity reads live in the **Home Assistant** set. The **Device control** set only sees entities you expose to voice assistants and has no logs or history.
4. **Use a dedicated account with least privilege.** Check current Home Assistant and provider documentation for the role required by the tools you intend to use. Some capabilities may require broader access; do not grant administrator access by default or assume that a role makes the connection read-only. If least-privilege access cannot be established, use only read-only diagnosis or do not connect.
5. **Know your URL.** Local: `http://homeassistant.local:8123`. Remote: your HTTPS External URL. The hostname you register must match the **Internal URL** or **External URL** in *Settings → System → Network*. Behind a reverse proxy or tunnel, trust its forwarded headers (see Home Assistant's [HTTP integration](https://www.home-assistant.io/integrations/http/#reverse-proxies)).

## Register the connection

The endpoint is `<your-url>/api/mcp` (Streamable HTTP). Use the **main** URL, not a per-set URL, and follow the provider's current documentation for how access settings apply. Pick one:

- **Guided:** ask the agent to connect Home Assistant. It asks for your URL, validates it, checks for an existing entry, shows the command and runs it only after you approve.
- **Copilot CLI:** `copilot mcp add --transport http home-assistant <your-url>/api/mcp`, then `/mcp` to sign in.
- **VS Code:** *Chat: Open Customizations → MCP Servers → Add Server (+) → HTTP*, enter the URL and ID `home-assistant`, then **Global → Copilot Global**.

Both clients read the same user file (`~/.copilot/mcp-config.json`), so one registration serves both on the same machine. It does not carry over to a remote or Dev Container session; register there too. If you use both a local and a remote address, register them under different names and keep only the reachable one enabled, and do not duplicate an entry that already exists.

## Authentication

Authentication is managed by the client. Sign in to Home Assistant in the browser when prompted, with the dedicated account. Never paste tokens into chat or a repository file.

Home Assistant uses OAuth 2.0 with client-ID metadata documents, not dynamic client registration, so a client may not complete sign-in. If so, use a long-lived token by reference: create the token for the dedicated account (*Profile → Security*), store it yourself in an environment variable `HA_MCP_TOKEN`, restart the client, and register with the header stored as a reference:

```console
copilot mcp add --transport http --header 'Authorization: Bearer ${HA_MCP_TOKEN}' home-assistant <your-url>/api/mcp
```

Keep the single quotes so your shell does not expand the variable. Check that the stored entry shows the literal `${HA_MCP_TOKEN}`.

## Permissions and data

| Item | Detail |
|------|--------|
| MCP reads (diagnostics) | Entity states and attributes, integration status, history statistics, system info, error/warning log entries, full logs, search |
| MCP action debugging | Only if an actual invocation tool and schema are exposed by the connected provider. Action search/catalog results alone do not provide invocation capability. Before state changes, the skill inspects script/automation effects, captures a baseline, and obtains explicit approval for the exact tool/action, target, parameters, expected side effects and any restoration calls. No blanket approval, dangerous physical effects, or disabling safety protections |
| MCP reloads/restarts | Not performed by the configuration workflow. For deployment, the user runs the scoped reload or restart after the configuration check; runtime debugging is a separate request |
| File reads (configuration) | YAML under the configuration folder you name. Never `secrets.yaml` values, `.storage/`, `.cloud/`, the database or logs |
| File writes (configuration) | Only the files in a diff you approved, after a restore point exists. Never restarts or reloads Home Assistant |
| Privacy | Logs, entity names, states and configuration files can reveal presence, coordinates, device inventory and network layout, and credential masking in logs is incomplete. File and tool content is sent to your model provider. The skills read only what the task needs and quote the minimum |
| Plain HTTP | A LAN `http://` address sends sign-in and data unencrypted across your network. Prefer HTTPS when the path crosses untrusted networks |

Before enabling the connection, run the MCP server review (`CHK-mcp-server` in `plugin-safety-gates`) against your endpoint. Decide the minimum supported access, whether action-capable tools are needed, plain HTTP on the LAN, and how to disable the connection. Do not assume a particular role or server option guarantees read-only behavior or action support.

## Smoke test

In a new session ask: *"Using Home Assistant, read the system info and current time. Do not change anything."* Expand the tool call and confirm it used your `home-assistant` connection. Inspect the actual tool list and schemas; a search tool is not proof that an invocation tool exists. A read-only smoke test does not prove the connection cannot change state. For action debugging, separately confirm the provider's supported permissions and invocation tool, then follow the approval gates above.

## Disable or remove

`copilot mcp disable home-assistant` or `copilot mcp remove home-assistant`, or use the controls in *MCP Servers* in VS Code. Then delete the dedicated account or revoke its token in Home Assistant. Uninstalling this plugin does not remove your registered connection.

## Known limitations

- **Sign-in not verified.** The registration commands and the stored configuration were checked with Copilot CLI, but sign-in against a live Home Assistant instance has not been exercised in either client. Use the token fallback if OAuth fails.
- History returns statistics, not individual state changes, and only for entities with statistics.
- Full log availability depends on the install type. Container installs have no log tool when the log file is disabled.
- Home Assistant's MCP server does not support notifications or sampling.
- **Configuration management** cannot run Home Assistant's configuration check unless Home Assistant is reachable where the command runs and you approve; otherwise you run it and share the output. A static review is not validation.
- It works on files it can reach. A remote instance's `/config` is out of reach unless mounted or checked out. The skill does not cover custom integrations, add-on or app configuration, or UI-managed dashboards.
- Syntax advice follows the Home Assistant documentation for your version. Layout recommendations are heuristics; packages are the default, not a requirement.

## Assets

### Skills (Core Logic)

- home-assistant-diagnostics: read-first diagnostics, approval-gated action debugging and guided connection setup; reference [WF-connect-home-assistant](skills/home-assistant-diagnostics/references/WF-connect-home-assistant.md)
- home-assistant-config: generic YAML configuration audit and management (packages first); references [WF-manage-ha-config](skills/home-assistant-config/references/WF-manage-ha-config.md), [CHK-ha-config-review](skills/home-assistant-config/references/CHK-ha-config-review.md), [KP-ha-yaml-structure](skills/home-assistant-config/references/KP-ha-yaml-structure.md), [KP-ha-yaml-authoring](skills/home-assistant-config/references/KP-ha-yaml-authoring.md)
