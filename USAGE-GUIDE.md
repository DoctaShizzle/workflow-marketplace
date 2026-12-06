# Workflow Marketplace - Installation Guide

This guide covers installing marketplace plugins and understanding usage types.

---

## Prerequisites: Enabling the Agent Plugin Marketplace

Use a VS Code/Copilot version with [plugin support](https://code.visualstudio.com/docs/agents/reference/agent-plugin-reference). Add `"chat.plugins.marketplaces": ["DoctaShizzle/workflow-marketplace"]` to your VS Code settings, preserving any existing marketplaces. This checkout already includes the setting.

---

## Method 1: Browse & Install via VS Code Agent Plugin Marketplace

### 1. Press `Ctrl+Shift+P` (Command Palette)

### 2. Select “Chat: Open Customizations” → Plugins and browse the marketplace

### 3. Browse plugins:

   - `plugin-core` — Core constraint mitigation (both modes)
   - `plugin-local` — Local LLM support (local mode only)
   - `plugin-safety-gates` — Safety checklists
   - `plugin-asset-builder` — Create/update assets
   - `plugin-shelly` — Standalone Shelly Pro JavaScript authoring and review
   - `plugin-dotnet` — [.NET conventions](plugins/plugin-dotnet/README.md) for .NET 8+ and C# 12+, including [manual, hybrid and Mapperly mapping](plugins/plugin-dotnet/skills/dotnet-mapping/SKILL.md)
     and [standalone Minimal APIs with OpenAPI 3.1](plugins/plugin-dotnet/skills/dotnet-api/SKILL.md) for ASP.NET Core 10+
   - `plugin-code-review` — [Code reviewer](plugins/plugin-code-review/README.md) for any stack; add `plugin-dotnet` for eligible C# changes
   - `plugin-github-integration` — GitHub workflow skill and hosted MCP tools
   - `plugin-home-assistant` — Home Assistant read-first diagnostics with approval-gated action debugging (you register your own MCP connection) and generic YAML configuration management with packages

### 4. Click "Install" on any plugin to install it into your workspace

### 5. Verify installation:

   - Open a new Copilot Chat session
   - Ask "what agents do you have?" — installed agents should appear

---

## Method 2: Install whole packages with Copilot CLI

```console
copilot plugin marketplace add DoctaShizzle/workflow-marketplace
copilot plugin marketplace browse workflow-marketplace
copilot plugin install plugin-core@workflow-marketplace
```

For on-device scripts, install `plugin-shelly@workflow-marketplace` on its own.
For live reads only, see [optional ShellyLanMan setup](plugins/plugin-shelly/README.md#optional-read-only-device-inspection).
For Home Assistant YAML scripts, install `plugin-home-assistant@workflow-marketplace`
instead. Neither scripting workflow needs a live device connection.

Add `plugin-local@workflow-marketplace` for local LLM workflows. For GitHub workflows install `plugin-safety-gates@workflow-marketplace` and, after reviewing its MCP definition, `plugin-github-integration@workflow-marketplace`. For Home Assistant install `plugin-home-assistant@workflow-marketplace`. Diagnostics needs you to register your own connection (see its [README](plugins/plugin-home-assistant/README.md#register-the-connection)); configuration review and management needs only access to your configuration folder ([details](plugins/plugin-home-assistant/README.md#configuration-management)). Manage plugins in the interface where you installed them.

**Upgrading an existing install:** refresh the catalog and update the installed plugins. Names and install commands are unchanged. For development, register the *whole plugin directory* with VS Code's `chat.pluginLocations`. Old workspace copies can shadow installed skills and agents. Do not copy the bundled `.mcp.json` into workspace or user MCP settings.

With core installed, try "Compare two ways to store offline edits", "Shorten this handoff without losing the rollback command", or "Fix this regression test-first". See the [core skill inventory](plugins/plugin-core/README.md#assets).

### Verify the GitHub MCP connection

In the intended session open **Chat: Open Customizations → MCP Servers**, review `workflow-github` and sign in through the host. Choose one approved connection if GitHub already appears. Ask the agent to **read** a known issue and check that the tool call used the selected server. See [GitHub MCP setup](plugins/plugin-github-integration/README.md#github-mcp-server) for permissions, disabling the server and fallback behavior.

---

## Cloud Mode Installation

This section is for cloud-based models (GPT, Claude Opus, GPT Solo, Luna, etc.).

### Required Plugins

- `plugin-core` — Core constraint mitigation skills (auto-detected)

### Recommended Plugins

- `plugin-github-integration` — GitHub workflows via MCP/CLI
- `plugin-safety-gates` — CHK-010 safety checklist (auto-loads before auto-mode actions)
- `plugin-asset-builder` — Create/update marketplace assets

### ⚠️ DO NOT INSTALL for Cloud Mode

- `plugin-local` — Contains local-only subagents that are NOT needed in cloud mode

### Why This Works for Cloud

- Skills **auto-detect** based on trigger conditions (no manual selection needed)
- All skills are **environment-agnostic** (work identically in both modes)
- Thin-layer agents (issue-triage) provide workflow guidance without containing core logic
- No hidden subagents needed — cloud models reliably auto-detect skills

### Cloud Model Compatibility
| Model Tier | Plugins | Notes |
|------------|---------|-------|
| Premium (GPT-4, Opus, GPT Solo) | plugin-core (+ optional) | Full auto-detection, larger context windows |
| Standard (Claude 3, GPT-3.5) | plugin-core (+ optional) | Standard auto-detection |
| Light (Luna, Haiku) | plugin-core (+ optional) | Conservative chunking, more checkpoints |

---

## Asset Usage Types

| Usage | Meaning | Example |
|-------|---------|---------|
| **Direct** | Explicitly invoked by name | asset-builder, issue-triage |
| **Hybrid** | Auto-detected OR invokable | issue-triage |
| **Orchestrated** | Only used by other agents, hidden from dropdown | chunk-processor, phased-planner |

> Orchestrated agents have `user-invocable: false` and pin skills via `skills: []` in Dependencies.

---

## Creating New Assets

Invoke **asset-builder** directly:

```
"create a new skill for X"
"add a thin-layer agent for Y workflow"
"add an MCP tool provider for this skill"
```

See [CONTRIBUTING.md](./CONTRIBUTING.md) and [ASSETS-SPECIFICATIONS.md](./plugins/plugin-asset-builder/ASSETS-SPECIFICATIONS.md) for conventions.

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Marketplace not visible | Check the repository slug in `chat.plugins.marketplaces`, update VS Code/Copilot and refresh the catalog |
| Copilot Chat doesn't show agents | Close all sessions and start fresh |
| Skill not auto-triggering | Verify the plugin is enabled and `skills/<skill-name>/SKILL.md` exists inside the package |
| Server or tools missing | Check the plugin and server are enabled, host transport support, sign-in and organization policy. A denied operation must not be retried with the CLI. |
| Asset not loaded | Check plugin README for install path |

---
