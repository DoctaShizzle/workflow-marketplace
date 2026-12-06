# MCP server review

Use before publishing, enabling, or updating a server. Review the configuration statically first: installing a plugin may make code runnable without a separate server trust prompt.

- [ ] Confirm who publishes the plugin **and** who controls the endpoint or executable. Compare a changed URL, command, permission or dependency pin against the previously approved version.
- [ ] Identify the consuming skill and minimum tools, repository scopes and data it needs. Review which host executes the server and what workspace data might leave it. Prefer read-only access when sufficient.
- [ ] For remote servers, verify the published endpoint, transport and HTTPS (except loopback). Reject credentials in URLs, headers or files. Headers are literal, not secret references; use client-managed authentication.
- [ ] For stdio, inspect the executable, separate arguments, environment and working directory. Verify package paths stay within the plugin (or designated data directory for `cwd`). Reject shell pipelines, unreviewed scripts, unpinned downloads and floating package versions, including `npx`/`uvx`.
- [ ] Parse the manifest-declared MCP file and check its `mcpServers` entries against the Copilot transport requirements. Check for duplicate IDs and duplicate connections in user/workspace settings. Do not enable both unintentionally.
- [ ] Explain how to disable the provider. Require host approvals for operations; a denied tool, scope or policy is **not** a reason to retry through another provider. Keep CHK-010 for auto-mode writes.

**Result:** record pass or the specific unresolved item. On failure, stop before enabling or distributing the server. On pass, offer an authorized, read-only smoke test; review is not consent to execute.
