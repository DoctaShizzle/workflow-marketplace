# Shelly scripting

**ID:** `plugin-shelly`  
**Version:** 0.1.2

Install `plugin-shelly@workflow-marketplace` for the
[Shelly Pro scripting skill](skills/shelly-pro-scripting/SKILL.md). It drafts
and reviews JavaScript that runs on a scripting-capable Shelly device. It
does not require Home Assistant, an MCP server or a device connection.

**First prompt:** “Write a Shelly Pro script that logs the component ID when
status changes. Do not switch any outputs.” The skill returns a read-only
draft and explains what to look for in the device console. For a script that
uses a specific component, supply the model, firmware and component ID.

For memory issues, try: “Review this Shelly script for peak memory usage and
suggest safe optimizations; don't deploy it.” Include the model, firmware and
any available script memory readings. The skill distinguishes static advice
from measurements made by the operator on the target device.

## Optional read-only device inspection

[ShellyLanMan](https://github.com/wimmme/shellylanman#-ai-assistants-mcp) is a
community bridge that talks to Shelly devices on your LAN via their API, not by
clicking through their web interface. It can run independently of Home Assistant.
The plugin does not install it or ship an MCP endpoint.

1. On your own trusted ShellyLanMan installation, open **Settings → MCP**, select
   **read-only** (not control or configure), and obtain its endpoint and token.
2. Register the **bridge's** HTTP MCP endpoint in your client's **user** settings,
   not the Shelly device URL. Use client-managed secret input for the bearer token;
   keep it out of chat, repositories and command history. Use loopback or a
   protected connection such as HTTPS or an authenticated tunnel, not a plaintext
   bearer token across an untrusted network.
3. Check the advertised tools. If tools to switch outputs, change configuration
   or run scripts appear, disconnect and correct the server permission first.
   Try: “Read only the model and firmware of my Shelly Pro named *Workshop*.
   Don't fetch scripts or change anything.” Substitute your device name.

Inspection results go to your AI client and potentially its model provider.
Script source can contain secrets even when the bridge itself is read-only.
To remove access, disable the connection in your client and revoke its token
or disable MCP on the bridge.

## Manual deployment

Use the device web UI yourself. Before replacing code, verify the device and
script slot, review the diff, save a rollback copy, and check whether the old
script is running or configured to auto-start. Treat **upload**, **run**, and
**enable auto-start** as separate decisions. Uploading a draft is not permission
to run it. No deployment or device control is performed by this plugin.
