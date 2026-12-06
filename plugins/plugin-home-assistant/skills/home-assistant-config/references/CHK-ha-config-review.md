# CHK: Home Assistant Configuration Review

Use this checklist for an audit or to self-review a proposed change. Check each item against the files in scope and report only what applies. The rules behind the checks are in [KP-ha-yaml-structure](KP-ha-yaml-structure.md) and [KP-ha-yaml-authoring](KP-ha-yaml-authoring.md).

**Severity:** `blocker` (configuration will not load, data or credentials are exposed, or two definitions fight), `major` (likely malfunction or silent failure), `minor` (maintainability), `info` (suggestion). Any blocker means `status: fail`; any major means `warn`.

**Review discipline:** read in bounded chunks (about five files at a time, `configuration.yaml` first). Cite `file:line` for every finding. Never put a secret value in evidence; name the key and the file only. A finding the files cannot prove is `unverified`, not a defect.

## Secrets and safety

| ID | Check | Severity |
|----|-------|----------|
| X-01 | No plaintext password, token, API key, bearer header or private URL in tracked YAML; each is a `!secret` reference | blocker |
| X-02 | `secrets.yaml` is not tracked in version control (ignored) | blocker |
| X-03 | Every `!secret <name>` has a matching key in `secrets.yaml` (compare names only); no `!secret` in UI-managed files | major |
| X-04 | `.storage/`, `.cloud/`, database and log files are not tracked | major |
| X-05 | Files to be shared (issues, forums, a public repo) are checked for coordinates, device IDs, MAC addresses and hostnames | info |

## Structure

| ID | Check | Severity |
|----|-------|----------|
| S-01 | No duplicate top-level key in one file (including a second `homeassistant:`) | blocker |
| S-02 | Every `!include*` target exists and has the shape its directive needs (list vs dict, one entry per file for `!include_dir_list`) | blocker |
| S-03 | No tab characters; 2-space indentation | blocker |
| S-04 | Included files do not repeat the parent key or carry extra indentation | major |
| S-05 | Folders loaded by a directory include contain `.yaml` files only (`.yml` is skipped) | major |
| S-06 | The UI-written includes (`automations.yaml`, `scripts.yaml`, `scenes.yaml`) stay wired when UI-created items exist | major |
| S-07 | `configuration.yaml` holds only `default_config`, the `homeassistant:` block (core settings and packages loader), the UI-written includes, `auth_providers` and system-wide infrastructure. Feature configuration (helpers, templates, scripts, automations) sits in packages. Report how many lines or keys are in `configuration.yaml` that could move, and recommend packages | minor |
| S-08 | Hand-written configuration is grouped by feature (packages). One-file-per-domain splits of feature logic and more than one extra layout are flagged as migration candidates | minor |

## Packages

| ID | Check | Severity |
|----|-------|----------|
| P-01 | The packages loader sits inside the single `homeassistant:` key | blocker |
| P-02 | `auth_providers` and other early-startup keys are in `configuration.yaml`, not a package | blocker |
| P-03 | Entity-keyed domain keys (`input_*`, `script`, ...) are unique across all packages and the main configuration | blocker |
| P-04 | Package names are unique, lowercase and without spaces; with `!include_dir_named`, file names are unique across sub-folders | major |
| P-05 | Platform entries inside packages use the grouped style | major |
| P-06 | No leftover legacy definition of anything moved into a package (same key, `id` or `unique_id` twice) | major |
| P-07 | One root key per domain per file; the package has one cohesive purpose; entity IDs carry the feature prefix; the file opens with a purpose comment | minor |
| P-08 | Physical device entity IDs are referenced in one place (mapping or wrapper), not scattered | minor |
| P-09 | For multi-device features, installation settings and per-device bindings are grouped separately from runtime state. Adding or disabling one device does not require copying the controller. See [organizing inputs and shared logic](KP-ha-scripting.md#organizing-inputs-and-shared-logic). | minor |

## Automations and scripts

| ID | Check | Severity |
|----|-------|----------|
| A-01 | Hand-written automations have a unique, quoted-if-numeric `id` and an `alias` | major |
| A-02 | State, time and numeric-looking values are quoted (`"on"`, `"home"`, `"07:00:00"`) | major |
| A-03 | `mode` is chosen deliberately wherever the run can overlap (delays, waits, frequent triggers) | major |
| A-04 | Waits have a `timeout`; loops are bounded; `time_pattern` intervals are reasonable | major |
| A-05 | Referenced entities, services and actions exist. Verify through the diagnostics skill (search) when connected; otherwise mark `unverified` | major |
| A-06 | Calls that need a result use `action: script.<name>` with `response_variable`, not `script.turn_on` | major |
| A-07 | Syntax is consistent: current keys (`triggers`/`conditions`/`actions`, `trigger:`/`action:`) or a deliberate legacy style, never mixed in one automation | minor |
| A-08 | `device_id` is used only where no entity-based option exists | minor |
| A-09 | `initial_state` is not set without a stated reason | minor |
| A-10 | Reusable scripts have `description` and documented `fields` | minor |

## Templates and helpers

| ID | Check | Severity |
|----|-------|----------|
| T-01 | Conversions on states that can be `unknown` or `unavailable` carry a default (`float(0)`) or an `is_number()` / `has_value()` guard | major |
| T-02 | Template entities have a stable `unique_id` | major |
| T-03 | Numeric wrapper entities have `availability`; `device_class`, `state_class` and unit agree | major |
| T-04 | The `template:` integration is used rather than legacy `platform: template` | minor |
| T-05 | No iteration over `states` or whole domains, or heavy `now()` use, in many entities | minor |
| H-01 | `initial:` is not set on user-adjustable helpers, unless seeded once on purpose | minor |
| H-02 | The same helper or automation is not defined in both YAML and the UI. Needs a registry check (diagnostics skill) or the user; otherwise `unverified` | major |

## Maintainability and validation

| ID | Check | Severity |
|----|-------|----------|
| M-01 | Header comments state purpose and edit points; no commented-out code or stale TODOs | minor |
| M-02 | Entity and file naming is consistent | minor |
| M-03 | The configuration is in version control with a `.gitignore` and a `secrets.yaml.example` | info |
| M-04 | Non-trivial setups have short design notes (what each package owns, why) | info |
| V-01 | Home Assistant's own configuration check has been run on the result and its outcome is recorded. A static review alone never counts as valid | required |
| V-02 | Anything called deprecated was checked against the release notes of the user's Home Assistant version | required |

## Output

```yaml
ha_config_review:
  status: pass | warn | fail          # fail = any blocker
  ha_version: "2026.11.1 | unknown"
  scope:
    root: "<path>"
    files_reviewed: ["configuration.yaml", "packages/heating.yaml"]
    not_reviewed: ["secrets.yaml (values never read)", ".storage/"]
  validation:
    static_review: done
    ha_config_check: not_run | passed | failed | user_reported
  findings:
    - id: P-03
      severity: blocker
      location: "packages/heating.yaml:12"
      issue: "input_boolean.heating_enabled is also defined in configuration.yaml:40"
      proposed_fix: "Remove the definition in configuration.yaml"
  unverified:
    - "A-05: could not check that sensor.boiler_temp exists (no connection)"
```
