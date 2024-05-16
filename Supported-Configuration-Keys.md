You can configure the behaviour of nudge-auto-updater with a YAML-formatted configuration file. By default, nudge-auto-updater will look for a configuration file named `configuration.yml` in the current working directory.

## Top-level keys
|	Name	| Type | Description	|
|-----------|------|----------------|
| `targets` | list | A list of Nudge `osVersionRequirements` rules to target. These rules are described in [targets](#targets)|
| `cve_urgency_levels` | list | A list of rules, defining macOS update enforcement cadences, and what CVE-related conditions are required to meet them. These rules are described in [cve_urgency_levels](#cve_urgency_levels)|
| `default_deadline_days` | int | Specifies the number of days after the macOS update release that will be set as Nudge's `requiredInstallationDate`, assuming that the release doesn't meet any of the rules defined in `cve_urgency_levels` (if any). |

## `targets`

## `cve_urgency_levels`