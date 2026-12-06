# Shelly scripting

**ID:** `plugin-shelly`  
**Version:** 0.1.0

Install `plugin-shelly@workflow-marketplace` for the
[Shelly Pro scripting skill](skills/shelly-pro-scripting/SKILL.md). It drafts
and reviews JavaScript that runs on a scripting-capable Shelly device. It
does not require Home Assistant, an MCP server or a device connection.

**First prompt:** “Write a Shelly Pro script that logs the component ID when
status changes. Do not switch any outputs.” The skill returns a read-only
draft and explains what to look for in the device console. For a script that
uses a specific component, supply the model, firmware and component ID.

Review and test on the intended firmware before enabling auto-start. Deployment,
script execution and device operation are outside the plugin's scope.
