# Home Assistant scripts and automations

Use this guide for YAML that makes a decision or calls an action. For a simple
notification, one automation may be enough. For several triggers controlling the
same device, make it clear which part is allowed to write.

## Package the feature, not the YAML domain

Put a hand-written feature in a Home Assistant **package**. Its helpers,
templates, scripts and automations can live together; don't scatter them across
four global files just because they have different top-level keys. Load packages
with `packages: !include_dir_named packages` inside the **existing** `homeassistant:`
mapping. Keep dashboard cards outside the package and leave unrelated or UI-owned
files alone. See [package structure and merge rules](KP-ha-yaml-structure.md)
before moving existing definitions.

Start with one file. Split only when there is a useful boundary: someone changing
an installation mapping should not have to edit the controller. For example, a
multi-zone monitor might grow from `zone_monitor.yaml` into an installation
package, per-zone runtime helpers and a shared controller. A single notification
does not need that layout.

## Organizing inputs and shared logic

| Practice | How to apply it |
|----------|-----------------|
| Bundle installation inputs | Keep site mappings, defaults and validity limits in one installation package. Group each device's key, enabled flag and entity bindings in one record. Leave secrets in `secrets.yaml`. |
| Separate settings from runtime state | Replacing a sensor should change one binding, not a script or dashboard. Keep session flags, timestamps and last-attempted values with runtime entities. |
| Share behavior across devices | Pass a device key to shared logic instead of copying a controller. Skip disabled devices; their missing sensors must not block enabled ones. |
| Normalize provider data once | Convert provider-specific fields, units and time intervals in an adapter so downstream scripts use the same format. |
| Capture inputs once per decision | Calculate from one evaluation time and snapshot of readings. Recheck live prerequisites before acting. Use script variables rather than persistent helpers for temporary values. |
| Separate presentation from control | Round and translate for display only. Keep stable keys independent of UI labels. A stale reading can be displayed as such without being used for control. |
| Test the assembled packages | Load the intended package set. Check that action references resolve, each shared target has one writer and disabled devices stay excluded. |

**A quick review question:** If a second zone is added tomorrow, what must change?
A new record and genuinely per-zone entities may be necessary. Copying a controller,
editing provider logic or repeating the same mapping in several scripts is a sign
that the inputs and behavior are not yet separated.

## Separate the decision from the write

| Responsibility | Practice |
|----------------|----------|
| Inputs | Map installation-specific entities once. Validate availability, units, freshness where time matters, and the relationship between readings. A reset cumulative counter is not a negative delivery, and `unknown` is not zero. |
| Decision | Calculate the desired outcome and reason separately from the action. Expose a proposed result in a template or trace so it can be observed without controlling anything. |
| Write | Have one path own commands to each shared target. Check enablement, manual override, input validity and current state immediately before calling the action. Prefer setting a desired state over toggling. |

## Sequence matters

- Choose the [run mode](https://www.home-assistant.io/docs/automation/modes/) for
  the resource being controlled. `single` drops overlapping runs; `restart`
  cancels the earlier sequence; `queued` preserves order but a queued decision
  may be stale. Use `parallel` only for genuinely independent effects. A mode
  on one automation does not serialize other writers.
- Repeated triggers should not duplicate commands merely because the same plan
  was calculated again. Keep **requested**, **last attempted** and **observed**
  state distinct. An action returning does not prove a physical device changed.
  If confirmation matters, use a bounded wait with an explicit timeout outcome.
- When a second action depends on the first taking effect, require confirmation
  before continuing. On missing or stale evidence, report the reason and take
  only the explicitly designed fallback. Do not invent a universal safe setting.
- After restart, reconcile restored helpers with fresh device state. Do not
  assume a delay, pending acknowledgement or in-flight sequence resumed.

## Review before enabling writes

Trace one normal sequence, then try an unavailable input, two identical triggers,
and a restart between request and confirmation. For a shared target, include
competing requests. State the expected **number and order of writes**, including
when there should be none. Prefer fixtures or template checks that need no device.
Run the existing HA configuration-check workflow separately: valid YAML does not
prove correct sequencing or that the device obeyed a command.

See also [Home Assistant script syntax](https://www.home-assistant.io/docs/scripts/).
