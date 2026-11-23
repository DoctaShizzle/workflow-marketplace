# Workflow: Repository Onboarding

**WF-ID:** WF-repo-onboarding  
**Status:** Ready  
**Owner:** github-integration-agent  
**Mode:** Auto + Manual

## Purpose

Onboards a new repository into the workflow marketplace system. Configures marketplace hooks, validates structure, and sets up initial workflow automation.

## Onboarding Checklist

### Phase 1: Prerequisites

- [ ] Repository cloned locally
- [ ] Host-managed GitHub authentication available (`gh auth status` only for CLI fallback)
- [ ] VS Code with GitHub Copilot extension installed
- [ ] `.vscode/` directory exists or can be created
- [ ] User has write access to repository

### Phase 2: Marketplace Hooks Setup

**Agent:** asset-builder (invoked explicitly)

**Process:**
```bash
# User runs:
"use asset-builder to onboard this repo to marketplace"

# asset-builder creates:
- .vscode/settings.json (marketplace configuration)
- marketplace-hooks.md (repo-specific activation)
```

**Output Files:**

#### `.vscode/settings.json`
```json
{
  "chat.plugins.marketplaces": ["DoctaShizzle/workflow-marketplace"]
}
```

#### `marketplace-hooks.md`
```markdown
# Marketplace Hooks for {repo-name}

## Activated Plugins
- plugin-core (all skills + thin agents)
- plugin-safety-gates (CHK-010)

## Mode: cloud

## Custom Triggers
// User-specific trigger overrides
```

### Phase 3: Plugin Installation

**Method 1: VS Code Marketplace (Recommended)**
1. `Ctrl+Shift+P` → "Chat: Open Customizations" → Plugins
2. Install `plugin-core` (required)
3. Install `plugin-safety-gates` (recommended)
4. Install `plugin-github-integration` (if GitHub workflows needed)
5. Install `plugin-local` (if local mode needed)

**Local development:** Register the complete plugin directories with `chat.pluginLocations`. Do not copy individual assets: doing so omits the package manifest and any bundled MCP configuration.

### Phase 4: Validation

**Auto Mode:**
1. Open new Copilot Chat session
2. Ask "what agents do you have?"
3. Verify: plugin-core skills and agents appear
4. Test: "help me plan a feature" → local-orchestrator or implementation-planner should activate

**Manual Mode:**
1. Check the enabled package's `skills/` and `com.github.copilot/agents/` for the expected components.
2. For GitHub workflows, check the session lists the approved `workflow-github` or equivalent connection.
3. Verify sign-in with a read-only issue lookup before attempting writes.

### Phase 5: Initial Workflow Setup

**Only if using the authorized CLI fallback instead of MCP:**
```bash
# Install gh CLI if not present
winget install --id GitHub.cli

# Authenticate
gh auth login

# Test connection
gh repo view
```

**For Local Mode:**
```bash
# Verify local model can access agents
# Test with bounded task
```

## Post-Onboarding

### GitHub Webhook Setup (Optional for Auto Mode)

To enable automatic triggering on GitHub events:

1. Go to Repository Settings → Webhooks
2. Add webhook: `https://your-vscode-server/webhook`
3. Content type: `application/json`
4. Events: Issues, Pull Requests, Pushes
5. Active: ✅

### CI/CD Integration (Recommended)

Add marketplace validation to your CI:

```yaml
# .github/workflows/marketplace-validate.yml
name: Marketplace Validation
on: [push, pull_request]
jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Validate marketplace structure
        run: |
          # Add validation scripts here
          # Check plugin.json versions match marketplace.json
          # Check all required files exist
```

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Agents not showing in Copilot Chat | Close all Copilot sessions, reopen |
| Missing skills | Verify enabled plugin contains `skills/<name>/SKILL.md` |
| GitHub auth failures | Verify the selected provider's account and scopes; stop on denied access |
| MCP not available | Check host transport support, plugin/server enablement and policy |
| Plugin not detected | Check `plugin.json` exists and is valid |

## Rollback

Disable or uninstall the plugins in the interface used for installation. Remove only the marketplace entry and activation hooks added during onboarding, preserving unrelated settings and customizations.

---

**Note:** This workflow is bundled as a reference file in the `github-integration` skill. It is invoked by `github-integration-agent` when users request repository onboarding.
