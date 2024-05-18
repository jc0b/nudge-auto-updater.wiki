You can configure the behaviour of nudge-auto-updater with a YAML-formatted configuration file. By default, nudge-auto-updater will look for a configuration file named `configuration.yml` in the current working directory.

## Top-level keys
|	Name	| Type | Description	|
|-----------|------|----------------|
| `targets` | list | A list of Nudge `osVersionRequirements` rules to target. These rules are described in [targets](#targets)|
| `cve_urgency_levels` | list | A list of rules, defining macOS update enforcement cadences, and what CVE-related conditions are required to meet them. These rules are described in [cve_urgency_levels](#cve_urgency_levels)|
| `default_deadline_days` | int | Specifies the number of days after the macOS update release that will be set as Nudge's `requiredInstallationDate`, assuming that the release doesn't meet any of the rules defined in `cve_urgency_levels` (if any). |

## `targets`
Targets in your configuration files must match existing targets in your nudge configuration which you wish for nudge-auto-updater to update. Each target in the list is a dictionary.
|	Name	| Type | Required | Description	|
|-----------|------|----------------|
| `target` | string | yes | Value must match a targets in your nudge configuration. Value can be "default" or some version that is targeted by |
|`update_to` | string | yes | Value can be "latest" or some macOS version. If value is "latest" this target will be updated to the latest version of macOS. If value is a macOS version, target will be updated to the latest version of macOS

## `cve_urgency_levels`