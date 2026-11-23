# KP: Home Assistant YAML Authoring

Conventions for the content of Home Assistant YAML: syntax, automations, scripts, templates, helpers and naming. Rules marked **official** come from the Home Assistant documentation. Rules marked **convention** are common practice and yield to the existing style of the repository.

**Version first.** Syntax and deprecations change between releases. Learn the Home Assistant version (`.HA_VERSION` in the config folder, the user, or system info through the diagnostics skill) before calling anything deprecated, and check that release's notes. Never invent options; look an option up in the integration's documentation for that version.

## 1. Syntax

- 2-space indentation, never tabs. **official**
- Home Assistant reads YAML 1.1: unquoted `on`, `off`, `yes` and `no` become booleans. Quote state values (`to: "on"`, `state: "home"`), times (`"07:00:00"`) and numeric-looking IDs (`id: "1700000000000"`). **official**
- Multi-line templates use `>` or `>-` block scalars. Quote single-line templates: `"{{ ... }}"`.
- Include tags (`!include*`, `!secret`, `!input`) are not understood by a plain YAML parser. A generic parser that fails on them is not evidence of a broken file.
- A file contains each top-level key once. Duplicates silently drop all but the last. **official**

## 2. Automations

**Current syntax (2024.10 and later):** plural `triggers:`, `conditions:` and `actions:`, with `trigger: state` and `action: light.turn_on` in place of `platform:` and `service:`. The older keys still load, so migrate them when you touch the automation or the user asks, not as a drive-by. Do not mix both styles inside one automation.

```yaml
automation:
  - id: hallway_light_on_motion
    alias: "Hallway: light on motion"
    description: "Why this exists, not what each line does."
    mode: restart
    triggers:
      - trigger: state
        entity_id: binary_sensor.hallway_motion
        to: "on"
    conditions:
      - condition: numeric_state
        entity_id: sensor.hallway_illuminance
        below: 20
    actions:
      - action: light.turn_on
        target:
          entity_id: light.hallway
```

- **`id` on every hand-written automation**: unique, text. It enables UI settings and debug traces. **official**
- **`alias` and `description`**: say what it does and why.
- **Choose `mode` on purpose.** `single` (default) drops a second run, `restart` suits debounce and timers, `queued` for runs that must not be lost, `parallel` for independent runs (set `max`). Do not leave the default on automations with delays or waits.
- **Debounce with `for:`** on the trigger instead of a delay action.
- **Prefer entity-based triggers and targets over `device_id`.** Device IDs are opaque and change if a device is removed and added again. Use device triggers only when no entity exists, for example remote button events. **convention**
- **Avoid `initial_state:`.** Without it, the on/off state is restored after a restart; with it, a disabled automation comes back on.
- **Name intermediate values with `variables:`** and use `choose:` or `if:` instead of long template conditions.
- **Actions that may fail** and are non-critical: `continue_on_error: true`. Waits: set `timeout` and handle `continue_on_timeout`.
- **No credentials** inside automations.

## 3. Scripts

- Give reusable scripts an `alias`, a `description` and typed `fields:` (with `selector:`).
- `mode: queued` when calls must not be dropped.
- **Return data** with `stop: ... response_variable:` and call the script as an action with `response_variable`. Call `action: script.<name>` to wait for completion; `script.turn_on` starts it and returns immediately, so it cannot return data.
- **Adapter pattern (convention).** When logic depends on a provider (a tariff API, a charger, a weather source), put the provider-specific part behind one script or template entity that returns a normalised shape. The rest of the configuration reads that contract only, so swapping the provider changes one file.

## 4. Templates and template entities

- Use the `template:` integration (state-based or trigger-based entities), not the legacy `platform: template` form. Migrate legacy entries when you touch them.
- **`unique_id` on every template entity.** Without it the entity cannot be customised in the UI. Keep it stable: changing it creates a new entity and orphans the old history.
- **Be defensive.** Give conversions a default: `states('sensor.x') | float(0)`, `| int(0)`. Check inputs with `is_number()` and `has_value()`. A bare `| float` raises an error on `unknown` or `unavailable`.
- **`availability:`** so a wrapper entity reports `unavailable` when its inputs are invalid, rather than a plausible wrong number.
- **Set `device_class`, `state_class` and `unit_of_measurement`** on numeric sensors that should have statistics. Setting `device_class` can make Home Assistant convert units; omit it deliberately when you want the unit preserved, and say why in a comment.
- **Reference specific entities**, not whole domains. Iterating `states` or `states.sensor` makes a template re-render on every change in that scope, and `now()` re-renders each minute. **official**
- Keep templates readable: `{% set %}` for named steps and `{# #}` comments for the why.
- Offline tests (render the Jinja with stub `states()` in CI) pay off only for complex logic. YAML-first is the default; add scripts or custom code only when YAML cannot express it. **convention**

## 5. Helpers (`input_*`, `counter`, `timer`, `schedule`)

- A helper defined in YAML cannot be edited in the UI. Define it in YAML only when it is part of reviewed logic.
- `initial:` is applied on every start and overrides the restored value. Omit it for user-adjustable values so they survive restarts. When a first-run default is needed, seed once behind an "initialized" marker boolean so later UI changes are not overwritten. **convention**
- Make bounds, units and icons explicit (`min`, `max`, `step`, `unit_of_measurement`, `icon`).

## 6. Reuse

- **Blueprints** when the same logic repeats with different entities (`use_blueprint:` with `input:`, file under `blueprints/automation/<source>/`). A blueprint is shared and versioned logic; do not edit an imported blueprint in place.
- **Packages** (see [KP-ha-yaml-structure](KP-ha-yaml-structure.md)) for a feature that spans domains.

## 7. Naming and comments

- Entity IDs and `unique_id` are `snake_case`, start with the feature or room, and are stable. Friendly names are short and human-readable.
- Renaming an entity ID breaks every reference to it (automations, dashboards, templates, history). Find all references first, change them in one commit and tell the user which UI-side references (dashboards, helpers) they must update.
- File header comment: purpose and edit points. Line comments: the why. No commented-out code and no stale TODOs. A comment that restates the next line is noise.

## 8. Dashboards

Dashboard definitions are separate from entity configuration. Keep a manually maintained dashboard or card in its own documented file or folder rather than inside a package, and do not assume a UI-managed dashboard can be edited from files.
