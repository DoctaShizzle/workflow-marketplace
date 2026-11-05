# Workflow Marketplace - Installation Guide

This guide covers three topics in order:
1. **Prerequisites** — ensuring the Agent Plugin Marketplace UI is available
2. Installing marketplace plugins from this repo (**via VS Code Agent Plugin Marketplace UI** or **manual file copy**)
3. Verifying your installation worked

---

## Prerequisites: Enabling the Agent Plugin Marketplace

The "Browse Agent Plugins" command in this guide requires the latest GitHub Copilot extension. Install or update it first:

**1. Open VS Code and press `Ctrl+Shift+X` (Extensions)**

**2. Search for "GitHub Copilot"** — look for the official Microsoft extension by GitHub

**3. Click "Update" if an update is available, or "Install" if not installed**

> The Agent Plugin Marketplace UI ships with the GitHub Copilot extension. If you see an older version, update to the latest — newer versions include the agent plugin marketplace features.

**4. Verify the command is available:**
- Press `Ctrl+Shift+P` and search for "Browse Agent Plugins"
- You should see `Agent: Browse Agent Plugins` in the results
- If it does not appear, ensure your Copilot extension is updated and signed into your GitHub account

Once you can see the command, continue with the installation methods below.

---

## Method 1: Browse & Install via VS Code Agent Plugin Marketplace

### Step-by-Step: Installing Plugins from the Marketplace

**1. Open VS Code and press `Ctrl+Shift+P` (Command Palette)**

**2. Search for "Browse Agent Plugins"** — you'll see `Agent: Browse Agent Plugins` in the results

**3. Click it** to open the Agent Plugin Marketplace view

**4. Browse plugins** using the search bar or categories:
   - Core constraint mitigation (`plugin-local-llm-core`)
   - Software engineering (`plugin-software-engineering`)  
   - GitHub integration (`plugin-github-integration`)
   - Safety layer (`plugin-safety-gates`)

**5. Click "Install" on any plugin** to install it into your workspace

> The marketplace reads the `catalog.json` from this repository and dynamically lists all available plugins with their descriptions, dependencies, and status (ready/draft).

**6. Verify installation:**
   - Open a new Copilot Chat session
   - Ask "what agents do you have?" — installed agents should appear in the list
   - Test by asking "help me plan a complex feature" — the orchestrator skill should activate

### Installing Multiple Plugins

- In the Agent Plugin Marketplace view, check all plugins you want to install
- Click **"Install Selected"** to bulk-install multiple plugins at once

---

## Method 2: Manual Installation (Terminal)

Use this for reproducible installs, multiple workspaces, or CI/CD.

### Install All Plugins via PowerShell

```powershell
$source = "C:\path\to\workflow-marketplace"
$dest = "$PWD\.agents"

mkdir -Force $dest\skills,$dest\knowledge-packs,$dest\workflows,$dest\checklists,$dest\templates

# Copy plugin-local-llm-core (required)
Copy-Item "$source\plugins\plugin-local-llm-core\assets\*" -Destination $dest -Recurse

# Copy optional plugins
Copy-Item "$source\plugins\plugin-software-engineering\assets\*" -Destination $dest -Recurse
Copy-Item "$source\plugins\plugin-github-integration\assets\specs" -Destination "integrations" -Recurse
```

---

## Quick Reference: Which Plugin Installs What

| Plugin | Purpose | Status | When to Install |
|--------|---------|--------|-----------------|
| `plugin-local-llm-core` | Core orchestrator + local LLM constraint mitigation | ✅ Ready | Always — install first, required by others |
| `plugin-software-engineering` | Full issue lifecycle (triage → design → plan → implement → review) | 🟡 Draft | If you process GitHub issues end-to-end |
| `plugin-github-integration` | GitHub bridge for auto-mode operations | 🟡 Draft | If you need auto-mode against real repos |
| `plugin-safety-gates` | Pre-execution safety checklists | ✅ Ready | Optional standalone safety layer |

---

## Asset Usage Types

Every asset has a usage type that determines how you interact with it:

| Usage | Meaning | Example |
|-------|---------|---------|
| **Direct** | You invoke explicitly by name/command | marketplace-contributor (create new assets), triage-agent (triage an issue) |
| **Hybrid** | Auto-detected for you, OR invokable directly | main-orchestrator skill, phased-planner (plan projects) |
| **Orchestrated** | Only used by other agents — never invoked directly | chunk-processor (chunking), CHK-010 (safety checks) |

The plugin `README.md` files specify the usage type for every asset they contain.

---

## Creating New Plugins or Assets

To create or update marketplace assets, invoke **marketplace-contributor** directly:

```
"create a new agent spec for X"
"update triage-agent with new triage rules"
"scaffold plugin-local-llm-core to add agent X"
```

Read `CONTRIBUTING.md` for full conventions. marketplace-contributor follows these standards automatically.

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| "Browse Agent Plugins" not showing in Command Palette | Ensure you have the latest Copilot extension installed (`Ctrl+Shift+X` → search "GitHub Copilot") |
| Copilot Chat doesn't show your agents | **Close all Copilot Chat sessions** and start a fresh one — agents load on session start, not while a session is active |
| Orchestrator skill not auto-triggering | Verify `SKILL-workflow-orchestrator.md` is in `.agents/skills/` (correct subdirectory matters for auto-detection) |
| Asset not loaded despite being installed | Check the plugin `README.md` for the exact install path — each asset type goes to a specific directory within `.agents/` |
| "Dependencies error" when installing plugin 2+ | Install `plugin-local-llm-core` first — other plugins may reference its knowledge packs |
| Agent plugin marketplace not available | Ensure your VS Code version supports agent customization (requires recent Copilot extension with agent plugin support) |

---

## Plugin Discovery

Browse `plugins/` in this repo to find available plugins by category:

| Category | Plugin |
|----------|--------|
| Core constraint mitigation | `plugin-local-llm-core` |
| Full software engineering | `plugin-software-engineering` |
| GitHub bridge | `plugin-github-integration` |
| Safety layer | `plugin-safety-gates` |

Each plugin's `README.md` answers: **What it does**, **When to install it**, and **Which assets it installs**.
