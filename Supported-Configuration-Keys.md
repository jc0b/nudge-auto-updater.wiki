You can configure the behaviour of nudge-auto-updater with a YAML-formatted configuration file. By default, nudge-auto-updater will look for a configuration file named `configuration.yml` in the current working directory.

## Top-level keys
|	Name	| Type | Description	|
|-----------|------|----------------|
| `targets` | list | A list of Nudge `osVersionRequirements` rules to target. These rules are described in [targets](#targets)|
| `cve_urgency_levels` | list | A list of rules, defining macOS update enforcement cadences, and what CVE-related conditions are required to meet them. These rules are described in [cve_urgency_levels](#cve_urgency_levels)|
| `default_deadline_days` | int | Specifies the number of days after the macOS update release that will be set as Nudge's `requiredInstallationDate`, assuming that the release doesn't meet any of the rules defined in `cve_urgency_levels` (if any). |

## `targets`
Targets in your configuration files must match existing targets in your nudge configuration which you wish for nudge-auto-updater to update. Each target in the list is a dictionary.
|	Key	| Type | Description	|
|-----------------------|--------|----------------------|
| `target` | string | Specifies the `targetedOSVersionsRule` in Nudge. |
| `update_to` | string | Specifies the macOS version this target should update to. This value can be "latest" if the `requiredMinimumOSVersion` should be the latest version of macOS. Otherwise this value can be a major version (e.g. 13), a minor version (e.g. 13.1) or a specific patch version (e.g. 13.1.1). In this case the `requiredMinimumOSVersion` will be set to the newest macOS version with a major version, minor version or patch version less than or equal to the specified value. |


## `cve_urgency_levels`