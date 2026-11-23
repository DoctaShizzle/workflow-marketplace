# WF: Connect Home Assistant

Guided, approval-gated setup for the Home Assistant MCP connection used by [home-assistant-diagnostics](../SKILL.md). The endpoint is different for every installation, so this plugin ships no `mcp.json`. The connection lives in the operator's **user** configuration (`~/.copilot/mcp-config.json`), which Copilot CLI and the VS Code Copilot harness on the same machine both read. Never write it into a repository file.

## 1. Check the Home Assistant side

Ask whether these are done; point to the [README](../../../README.md#configure-home-assistant) if not. Do not ask for credentials.

- The **Model Context Protocol** integration is enabled (*Settings → System → AI*).
- **Read-only** is on for the Main URL.
- An administrator account exists for the Home Assistant tool set, ideally a dedicated one.

## 2. Ask for the URL

Ask: *"What address do you use to open Home Assistant from this machine?"* Accept a base URL (`https://ha.example.com`, `http://homeassistant.local:8123`) or the full endpoint. If the user reaches it both locally and remotely, ask which to register now, and register the other under a different name only if they want both (one enabled at a time).

## 3. Validate and normalise

| Check | Rule |
|-------|------|
| Shape | Absolute `http`/`https` URL. No user info, query or fragment. No token anywhere in the URL |
| Path | Strip a trailing `/`; append `/api/mcp` when missing. Use this main URL, not a per-set URL, so Read-only applies |
| Scheme | Public hostnames: `https` only. `http` only for loopback, private-range (`10/8`, `172.16/12`, `192.168/16`), link-local, `.local` or single-label hosts |
| Plain HTTP | Say that sign-in and Home Assistant data then cross the network unencrypted. Require an explicit yes, and recommend HTTPS when the path crosses untrusted networks |
| Hostname | It must match the **Internal URL** or **External URL** in *Settings → System → Network*, or OAuth discovery fails |

Reject anything else and explain why. Do not "fix" it silently.

## 4. Check for an existing connection

Run `copilot mcp list` (and `copilot mcp get <name>` when something looks similar), or ask the user to look in **Chat: Open Customizations → MCP Servers**. If a Home Assistant entry already points at this instance, reuse it. Do not add a second one for the same instance.

## 5. Review

Walk the user through the CHK-mcp-server items that apply (from `plugin-safety-gates`, when installed): who controls the endpoint (the operator), minimum access (read-only, dedicated admin), transport (HTTPS, or acknowledged LAN HTTP), no secrets in files, and how to disable it. Stop on any unresolved item.

## 6. Register, with explicit approval

Show the exact command and the file it writes, and run it **only after the user says yes**. Otherwise print it for the user to run.

```console
copilot mcp add --transport http home-assistant <normalised-url>
```

For VS Code: **Chat: Open Customizations → MCP Servers → Add Server (+) → HTTP**, enter the URL and the ID `home-assistant`, then **Global → Copilot Global**.

Never pass a secret with `--header` or `--env`, and never edit the file to contain one.

## 7. Sign in

Open `/mcp` in Copilot CLI (or the server's **Authenticate** action in VS Code), select `home-assistant` and sign in to Home Assistant in the browser with the dedicated account.

If sign-in fails, the client may not support Home Assistant's client-ID metadata flow. Offer the token fallback and let the **user** do the secret steps outside the chat:

1. Create a long-lived access token for the dedicated account (*Profile → Security*).
2. Store it in an environment variable named `HA_MCP_TOKEN` in the host environment, and restart the client.
3. Register by reference, in single quotes so the shell does not expand it:

   ```console
   copilot mcp add --transport http --header 'Authorization: Bearer ${HA_MCP_TOKEN}' home-assistant <normalised-url>
   ```

4. Confirm the stored entry shows the literal `${HA_MCP_TOKEN}`, not the token.

## 8. Verify

If tools do not appear, reopen `/mcp` or start a new session. Then run a read-only smoke test: read Home Assistant system info and the current time, and inspect the tool call to confirm it used this connection. Check that no `Call action` or `Reload config entry` tool is listed; if one is, Read-only is off (see the README).

## 9. Disable or remove

`copilot mcp disable home-assistant` or `copilot mcp remove home-assistant`. Then revoke the token or the account's access in Home Assistant.
