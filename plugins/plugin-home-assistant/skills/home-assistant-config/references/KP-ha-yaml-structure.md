# KP: Home Assistant YAML Structure

How to organise Home Assistant YAML so it stays readable, mergeable and safe to change. **The pack steers toward packages: hand-written configuration lives in packages grouped by feature, and `configuration.yaml` stays as small as possible** (sections 2, 4 and 9). Rules marked **official** come from the Home Assistant documentation (Configuration, Splitting up the configuration, Packages, Secrets). Rules marked **convention** are widely used practice. Style conventions (naming, comments, syntax generation) yield to an existing repository's own style; the layout recommendation does not, but it is made as a proposal and never imposed.

## 1. Where does a setting belong?

| Situation | Put it in |
|-----------|-----------|
| The integration or helper has a UI flow and the user manages it there | The UI. Do not mirror it in YAML (**convention**) |
| The integration is YAML-only, or the logic is complex enough to review in a diff | Hand-written YAML in a **package** (section 4) |
| Something the UI generates (`automations.yaml`, `scripts.yaml`, `scenes.yaml`, `.storage/`) | Leave it to the UI (see section 5) |
| A value that must stay private | `secrets.yaml` (section 6) |

One definition per entity. The same helper or automation defined in both the UI and YAML, or in two files, is the most common cause of duplicate and orphaned entities.

## 2. The job of `configuration.yaml`

**Convention: as little as possible.** It is a loader plus core settings, never a home for feature logic. Every helper, template, script or automation you add there makes the file longer to read and harder to review, and mixes unrelated features in one diff. Put that content in a package instead (section 4).

What legitimately stays in `configuration.yaml`:

- `default_config:` and the UI-written includes (`automation`, `script`, `scene`). **official**: a fresh install creates them and they should not be removed.
- One `homeassistant:` key with core settings and the packages loader. A packages loader or `customize:` include belongs **inside** it. A second root `homeassistant:` key is a duplicate key, and only one survives. **official**
- `auth_providers`. It is processed early at startup, before packages. **official**
- Optionally, system-wide infrastructure that is not a feature (`http`, `recorder`, `logger`). Either leave it here or put it in one dedicated package (for example `system.yaml`); choose one and stay consistent.

Rules for any included file: do not repeat the parent key, and do not indent the file to match its parent. **official**

A healthy `configuration.yaml` fits on one screen.

## 3. Include directives

| Directive | File content | Result |
|-----------|--------------|--------|
| `!include file.yaml` | Valid YAML for that spot | The value at that key |
| `!include_dir_list dir` | **One** entry per file | A list, ordered by file name |
| `!include_dir_merge_list dir` | A list per file | One merged list |
| `!include_dir_named dir` | Anything | A dict mapping **file name (without extension)** to its content |
| `!include_dir_merge_named dir` | A dict per file | One merged dict |

All **official**:

- Directory includes are recursive and read only `.yaml` files. `.yml` files are ignored by them (a direct `!include` of a `.yml` file works).
- Includes can be nested.
- With `!include_dir_named`, file names must be unique across all sub-folders, because the name is the key.
- Indentation is 2 spaces and never tabs.

**Several blocks of the same domain.** A repeated top-level key such as `sensor:` twice is a duplicate key and only the last one wins (the log warns `contains duplicate key`). Use a different **label** per block (`automation ui:`, `automation manual:`), which works for `automation`, `script`, `template` and the platform-based domains. **official** If a domain does not accept several keys, use a package.

## 4. Packages: the default home for hand-written configuration

A package bundles configuration from several domains into one named unit. **official** Make it the default for anything hand-written that belongs to a feature.

Why (**convention**): each file explains one capability end to end; concerns stay separate; a diff touches one feature; a feature is added or retired by adding or deleting one file; and `configuration.yaml` stays readable.

Target layout:

```text
configuration.yaml     # default_config, homeassistant: (core + packages loader), UI includes
secrets.yaml           # never committed
automations.yaml       # written by the UI, left alone
packages/
  heating.yaml         # helpers, templates, scripts and automations for heating
  irrigation.yaml
  presence.yaml
```

Sub-folders may group packages by area (`packages/climate/heating.yaml`). With `!include_dir_named`, file names must still be unique across all sub-folders.

```yaml
# configuration.yaml: the loader nests under the one homeassistant: key
homeassistant:
  packages: !include_dir_named packages
```

```yaml
# packages/<feature>.yaml: the file name is the package name
input_boolean:
  <feature>_enabled:
    name: "<Feature> enabled"
template:
  - binary_sensor:
      - name: "<Feature> active"
        unique_id: <feature>_active
        state: "{{ is_state('input_boolean.<feature>_enabled', 'on') }}"
automation:
  - id: <feature>_log_enabled
    alias: "<Feature>: log when enabled"
    triggers:
      - trigger: state
        entity_id: input_boolean.<feature>_enabled
        to: "on"
    actions:
      - action: system_log.write
        data:
          message: "<Feature> enabled"
```

Two loader forms (**official**):

| Loader | Package name | File shape | Pick it when |
|--------|--------------|------------|--------------|
| `!include_dir_named packages` | File name | Same shape as under `packages:`, so snippets copy and paste from `configuration.yaml` | One package per file (the default choice) |
| `!include_dir_merge_named packages` | Top-level key inside the file | One extra indent level | Several packages per file, or sub-folders that group related packages |

Merge rules (**official**):

1. Platform-based domains (`light`, `switch`, `sensor` with `platform:` entries) always merge. In a package, platform entries must use the grouped style (all platforms under the domain key).
2. Domains keyed by entity name (`input_boolean`, `input_number`, `script`, ...) need **unique keys across all packages and the main configuration**. The same key twice is an error.
3. Any other domain can merge only if its non-list keys are defined once. List-based domains such as `automation` and `template` merge their entries across packages.

Package names are lowercase with no spaces. Customisations live under `homeassistant: customize:` inside the package.

**Design rules (convention):**

- **Group by feature or responsibility, not by domain.** A package named after the feature holds its helpers, template entities, scripts and automations together, so one file explains one capability.
- **One root key per domain per file.**
- **Prefix every entity ID and `unique_id`** with the feature name so collisions are impossible and entities sort together.
- **Keep it cohesive and bounded.** When a package mixes unrelated concerns or grows hard to review, split by responsibility, for example `<feature>_inputs` (mappings to physical devices and tunable constants), `<feature>_entities` (runtime helpers and wrapper entities), `<feature>_logic` (automations and scripts). Size is a prompt to look, not a rule.
- **Isolate device mappings.** Reference physical entities in exactly one place (an inputs package or a template wrapper entity) and have the logic read the wrapper. Replacing a device then changes one file.
- **Start each file with a comment** stating its purpose and which parts a user is expected to edit.
- **Moving configuration into packages** (**convention**): add the loader inside the existing `homeassistant:` key, then migrate one feature at a time. In the **same** change, create the package, move the feature's definitions into it and delete the originals from `configuration.yaml`, domain files or other packages. A leftover copy causes duplicate-key errors or two entities. Run the configuration check after each feature, not at the end.

## 5. Files the UI owns

- `automations.yaml`, `scripts.yaml` and `scenes.yaml` are written by the UI. It rewrites them, drops comments and reorders keys. **official** (the docs say not to edit `automations.yaml` manually).
- Hand-written automations go **in the package of their feature** (section 4). Automations that belong to no feature may use a labeled block next to the UI file (`automation manual: !include_dir_merge_list automations/` beside `automation ui: !include automations.yaml`), which is the fallback, not the default. **official** for the labeled blocks.
- Automations in YAML (packages included) are not editable in the UI editor; only those in `automations.yaml` are. Say so when proposing to move an existing UI automation into a package, and move one only if the user accepts that.
- `.storage/` holds the entity, device and area registries, authentication and UI-managed helpers and dashboards. Never edit it by hand. Home Assistant overwrites it and a mistake can lock users out or corrupt the registry. **convention**, strongly.
- The database (`home-assistant_v2.db*`), logs and `.cloud/` are runtime data, not configuration.

## 6. Secrets

- Replace credentials, tokens, coordinates you consider private, URLs with embedded keys and similar with `!secret <name>` and keep the value in `secrets.yaml`. **official**
- Home Assistant resolves a secret from a `secrets.yaml` next to the including file, then walks up parent folders until the folder with `configuration.yaml`. **official**
- `!secret` does not work in the UI editor for automations and scripts. **official** Do not put it in UI-managed files.
- Never commit `secrets.yaml`. Commit a `secrets.yaml.example` with placeholder values so a new checkout knows the keys. **convention**
- Secret **names** may be discussed. Secret **values** are never read aloud, copied or moved by an agent.

## 7. Version control

**Convention:** keep the configuration directory in git. Ignore at least `secrets.yaml`, `.storage/`, `.cloud/`, `*.db*`, `*.log*`, `deps/`, `tts/`, `.HA_VERSION` and editor folders. Commit hand-written YAML, `.gitignore` and the example secrets file. Check what the repository actually ignores before relying on this list.

## 8. Reload or restart

Run the configuration check first (see [WF-manage-ha-config](WF-manage-ha-config.md)), then:

- **Reload** when only entries inside a domain Home Assistant can already reload changed (automations, scripts, scenes, template entities, helpers, groups, customisations). The options are under *Developer tools → YAML*.
- **Restart** when the package loader or `homeassistant:` core keys changed, when a new integration or domain appears, when a file is added to or removed from a package folder and you are unsure it is picked up, or when the YAML page offers no reload for that domain.
- When unsure, recommend a restart **after** a passing check. The user performs either action. The skill never does.

## 9. Choosing a layout

**Default: packages by feature, with a minimal `configuration.yaml`.** Apply it as follows (**convention**):

| Situation | Layout |
|-----------|--------|
| New hand-written configuration | A package. Propose its name and contents; create it with the usual approval |
| Existing configuration with feature logic in `configuration.yaml` or domain files | Recommend migrating, one feature at a time (section 4). Do it only when the user asks |
| A feature that grows large | Split the package by responsibility (see the design rules), still named after the feature |
| The same logic repeated for several devices | A blueprint for automations, or one entry per device inside the feature's package |
| An item that belongs to no feature (a one-off automation) | A small `misc`-style package, or the labeled-block fallback (section 5) |
| Items created in the UI | Leave them in the UI files, untouched |
| System-wide infrastructure (`http`, `recorder`, `logger`) | `configuration.yaml` or one `system` package, consistently |

Do not use one file per domain (`sensor.yaml`, `automation.yaml`) as the primary structure for features: it splits one capability across many files, which is what packages avoid. Domain directory includes remain fine for a large collection of homogeneous items.

If the user prefers to keep their current layout, say once that packages would reduce what sits in `configuration.yaml`, then follow their choice for the change at hand. Do not reorganise a working configuration unprompted, because moving files is a large diff and every moved entity needs a configuration check.
