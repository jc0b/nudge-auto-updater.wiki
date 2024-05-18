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
|-------|------|----------------|
| `target` | string | Specifies the `targetedOSVersionsRule` in Nudge. |
| `update_to` | string | Specifies the macOS version this target should update to. This value can be "latest" if the `requiredMinimumOSVersion` should be the latest version of macOS. Otherwise this value can be a major version (e.g. 13), a minor version (e.g. 13.1) or a specific patch version (e.g. 13.1.1). In this case the `requiredMinimumOSVersion` will be set to the newest macOS version with a major version, minor version or patch version less than or equal to the specified value. |


## `cve_urgency_levels`
These levels are an ordered list of conditions (`cve_urgency_conditions`), which are evaluated top-to-bottom against the (public) CVEs patched by a given macOS update.
If your organisation has macOS update enforcement SLAs based on e.g. the number of critical CVEs in a macOS update, you can specify those here.

|	Key	| Type | Required | Description	|
|-------|------|----------|-------------|
| `cve_urgency_conditions` | dict | yes | A set of conditions to check the CVEs that a macOS update fixes against. Structure is documented in [cve_urgency_conditions](#cve_urgency_conditions) | 
| `deadline_days` | int | yes | Specifies the number of days after the macOS update release that will be set as Nudge's `requiredInstallationDate`, if this rule is met. |
| `name` | string | no | A human-readable name for the `cve_urgency_level`. This will be used in the results output of both the Slack webhook and the Markdown file. If no name is set for a `cve_urgency_level`, it will be printed in results output as "level x", where x is the level's position in the `cve_urgency_levels` list ([zero-indexed](https://en.wikipedia.org/wiki/Zero-based_numbering)). |
| `conjunction` | bool | no | Defaults to `False`. Determines whether rules are evaluated as a conjunction (logically `AND`ed together, all rules must be true), or as a disjunction (logically `OR`ed together, at least one rule must be true). |


## `cve_urgency_conditions`
|	Key	| Type | Required | Description	|
|-------|------|----------|-------------|
| `max_baseScore` | int |||
| `average_baseScore` | int |||
| `max_exploitabilityScore` | int |||
| `average_exploitabilityScore` | int |||
| `max_impactScore` | int |||
| `average_impactScore` | int |||
| `number_CVEs` | int |||
| `number_actively_exploited_CVEs` | int |||
| `fraction_actively_exploited_CVEs` | float |||
| `formulas` | list |||