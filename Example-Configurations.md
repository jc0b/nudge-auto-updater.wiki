## Basic Configuration

> ![INFO]
> This is the default configuration for nudge-auto-updater if no configuration file is specified, and no `configuration.yml` file is found in the working directory.

This configuration:
* Will always update the "default" target to the latest version of macOS available
* Applies a default deadline of 14 days after the release date, *unless*:
	* more than 75% of the CVEs patched in this release are being actively exploited, in which case the deadline is 7 days after this releases release date.

```yaml
---
targets:
  - target: "default"
    update_to: "latest"
cve_urgency_levels:
- cve_urgency_conditions:
    fraction_actively_exploited_CVEs: 0.75
  deadline_days: 7
  name: "urgent"
default_deadline_days: 14
```