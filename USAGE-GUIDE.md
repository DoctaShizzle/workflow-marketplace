# Workflow Marketplace - Installation Guide

This guide covers two ways to install marketplace plugins: **via VS Code UI** (primary) and **PowerShell** (batch/CI). Both copy the same files — choose whichever you prefer.

---

## Method 1: VS Code UI (Primary)

The most common way is to use VS Code's terminal panel to copy plugin assets into your workspace's `.agents/` directory.

### Step-by-Step: Installing via VS Code UI

**1. Open a fresh workspace** (any project — the marketplace assets are workspace-scoped, not repo-scoped).

**2. Install `plugin-local-llm-core` (required first):**

Open **Terminal > New Terminal** (`` Ctrl+` ``) and run:

```powershell
# Create the agent directories
mkdir -Force .agents\skills,.agents\knowledge-packs,.agents\workflows,.agents\checklists,.agents\templates

# Copy all plugin-local-llm-core assets, preserving directory structure
Copy-Item "C:\path\to\workflow-marketplace\plugins\plugin-local-llm-core\assets\*" -Destination ".agents" -Recurse
```

> **Tip:** Replace `C:\path\to\workflow-marketplace` with the actual path on your machine. You can paste directly by right-clicking the folder in File Explorer and copying as path.

**3. Install additional plugins (optional):**

```powershell
# plugin-software-engineering
Copy-Item "C:\path\to\workflow-marketplace\plugins\plugin-software-engineering\assets\*" -Destination ".agents" -Recurse

# plugin-github-integration (requires integrations folder)
mkdir -Force integrations
Copy-Item "C:\path\to\workflow-marketplace\plugins\plugin-github-integration\assets\specs\*" -Destination "integrations" -Recurse
Copy-Item "C:\path\to\workflow-marketplace\plugins\plugin-github-integration\assets\project-board\*" -Destination ".agents" -Recurse

# plugin-safety-gates (standalone)
Copy-Item "C:\path\to\workflow-marketplace\plugins\plugin-safety-gates\assets\checklists\CHK-010.md" -Destination ".agents\checklists\"
```

**4. Restart Copilot Chat:**

Close any open Copilot Chat sessions and start a new one. The marketplace agents will now be loaded.

**5. Verify installation:**

Ask Copilot: *"what agents do you have?"* — the orchestrator should list all installed agents.

---

### Step-by-Step: Installing via VS Code Command Palette (No Terminal)

If you prefer not to use the terminal, you can copy files through VS Code's Explorer:

**1. Open two explorer panes:**
   - Left pane: your current workspace (the one where `.agents/` will live)
   - Right pane: `workflow-marketplace` repo (`View > Open Folder` → browse to it)

**2. For each plugin, copy the entire `assets/` folder:**
   - In the right Explorer pane, navigate to `plugins\plugin-local-llm-core\assets\`
   - Right-click the `assets` folder → **Copy** (or `Ctrl+Shift+C`)
   - Go back to your workspace's left Explorer pane
   - Paste into `.agents/` directory (create it first if needed: right-click in Explorer → **New Folder**)

**3. Verify by checking that `.agents/` now contains:**
```
.agents/
├── skills/
├── knowledge-packs/
├── workflows/
└── AGT-*.agent.md files
```

---

### Installing Individual Agents

If you only want specific agents (not the full plugin), navigate in the right Explorer pane to `plugins\<plugin-name>\assets\<subfolder>\<agent-file>.agent.md`, copy just that file, and paste it into your workspace's `.agents/` directory.

| Agent | From | Install To |
|-------|------|-----------|
| All agents from one plugin | `plugins/<name>/assets/` | `.agents/` (preserving subdirs) |
| Single agent | `plugins/<name>/assets/<subfolder>/<AGT-XXX.agent.md>` | `.agents/` (at root level) |

---

## Method 2: PowerShell (Batch/CI)

Use this for reproducible installs, multiple workspaces, or CI/CD.

### Install All Plugins at Once

```powershell
$source = "C:\path\to\workflow-marketplace"
$dest = "$PWD\.agents"

mkdir -Force $dest\skills,$dest\knowledge-packs,$dest\workflows,$dest\checklists,$dest\templates

# Copy plugin-local-llm-core (required)
Copy-Item "$source\plugins\plugin-local-llm-core\assets\*" -Destination $dest -Recurse

# Copy optional plugins
Copy-Item "$source\plugins\plugin-software-engineering\assets\*" -Destination $dest -Recurse
Copy-Item "$source\plugins\plugin-safety-gates\assets\checklists" -Destination "$dest" -Recurse
```

### Verify After PowerShell Install

```powershell
Get-ChildItem -Path .agents -Recurse | Select-Object FullName
```

---

## Quick Reference: Which Plugin Installs What

| Plugin | Copy To | When to Use |
|--------|---------|-------------|
| `plugin-local-llm-core` | `.agents/` (all subdirs preserved) | Always — install first, required by others |
| `plugin-software-engineering` | `.agents/` (all subdirs preserved) | If you process GitHub issues end-to-end |
| `plugin-github-integration` | `.agents/` + `integrations/` | If you need auto-mode against real repos |
| `plugin-safety-gates` | `.agents/checklists/` | Optional standalone safety layer |

---

## Asset Usage Types

Every asset has a usage type that determines how you interact with it:

| Usage | Meaning | Example |
|-------|---------|---------|
| **Direct** | You invoke explicitly by name/command | AGT-009 (create new assets), AGT-010 (triage an issue) |
| **Hybrid** | Auto-detected for you, OR invokable directly | SKILL-workflow-orchestrator, AGT-002 (plan projects) |
| **Orchestrated** | Only used by other agents — never invoked directly | AGT-001 (chunking), CHK-010 (safety checks) |

The plugin `README.md` files specify the usage type for every asset they contain.

---

## Creating New Plugins or Assets

To create or update marketplace assets, invoke **AGT-009 MarketplaceContributor** directly:

```
"create a new agent spec for X"
"update AGT-010 with new triage rules"
"scaffold plugin-local-llm-core to add AGT-017"
```

Read `CONTRIBUTING.md` for full conventions. AGT-009 follows these standards automatically.

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Copilot Chat doesn't show your agents | **Close all Copilot Chat sessions** and start a fresh one — agents load on session start, not while a session is active |
| Orchestrator skill not auto-triggering | Verify `SKILL-workflow-orchestrator.md` is in `.agents/skills/` (correct subdirectory matters for auto-detection) |
| Asset not loaded despite being installed | Check the plugin `README.md` for the exact install path — each asset type goes to a specific directory within `.agents/` |
| Dependencies error when installing plugin 2+ | Install `plugin-local-llm-core` first — other plugins may reference its knowledge packs |
| "The .agents folder is not visible" | `.agents` starts with a dot (hidden folder). In Explorer, enable **View > Show > Hidden items** or just type the path directly |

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
