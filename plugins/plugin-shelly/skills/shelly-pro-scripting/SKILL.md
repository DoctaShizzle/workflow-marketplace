---
name: shelly-pro-scripting
description: "Write or review on-device Shelly Script for a scripting-capable Shelly Pro. Use for device events, status callbacks, timers and RPC; not for Home Assistant YAML."
---

# Skill: Shelly Pro Scripting

## Metadata

| Field | Value |
|-------|-------|
| Usage | direct |
| Status | ready |
| Created | 2026-12-06 |
| Category | Integration |
| Dependencies | None; no Home Assistant, MCP server or network access required |
| KnowledgePacks | [] |

### Trigger Conditions

| Condition | Behavior |
|-----------|----------|
| Draft a Shelly Pro device script | Establish the device contract and start with observation |
| Review existing device JavaScript | Check firmware compatibility, callback lifetime, resource use and effects |

## Establish the device contract

Use the exact model, firmware, device profile and component IDs if the request depends
on them. A Pro meter is not necessarily a relay; never infer `switch:0` from the
product family. If details are missing, give a component-independent draft or ask
for the specific missing fact. Use the manufacturer's [scripting tutorial](https://shelly-api-docs.shelly.cloud/gen2/Scripts/Tutorial/)
and the device's matching component/RPC documentation. Write for Shelly's embedded
JavaScript runtime, not Node or a browser; don't assume npm, DOM, promises or `fetch`.

## Starter: observe without switching anything

For "tell me when a component reports a change", start with:

```javascript
function reportChange(update) {
  if (update && update.component && update.delta) {
    print("Status changed:", update.component);
  }
}

Shelly.addStatusHandler(reportChange);
```

This logs the component ID on a **status delta**, not an initial snapshot. No line
is expected until a component reports a change. Once the target is known, filter
by its component ID and relevant delta field before doing work. Test for field
presence rather than truthiness when `false` or `0` is a meaningful update.

## Authoring and review

- Register handlers once at startup. Use status callbacks for state changes and
  event callbacks for discrete events. Prefer either over frequent polling.
- Keep callbacks short. Use a bounded timer rather than sleeping or busy-waiting;
  retain its handle and clear or reuse it instead of creating a timer per event.
  Bound history, concurrent RPCs and log frequency on a busy device.
- For `Shelly.call`, handle the callback's error code before using the result.
  Release any in-flight guard on success **and** error. Retry only when appropriate,
  with a delay and a limit; don't replay a toggle after an ambiguous timeout.
- Define startup and reconnect behavior. Do not assume in-memory state survived
  a reboot. Read current state before proposing a change, avoid feedback from the
  script's own updates, and preserve manual overrides. Do not log secrets.
- For a control request, identify the exact output, expected effect, failure
  behavior and recovery before drafting a write. Never assume "off" or "on" is
  universally safe. Leave electrical protection and interlocks intact.

Return the draft or review findings, model/firmware assumptions, and a short
operator check: expected event, unexpected event, restart and RPC failure if
applicable. Start in observation mode with auto-start disabled. This skill does
not connect, upload, start the script, enable auto-start or operate equipment.
Distinguish a static review from a test on the target firmware.
