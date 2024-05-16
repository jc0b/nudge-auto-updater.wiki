nudge-auto-updater supports the following environment variables:

|	Environment Variable	| Default Value | Description	|
|-----------------------|--------|----------------------|
| `VULNCHECK_API_KEY` | n/a | A VulnCheck API key for getting CVE data. It is **required** to set either this environment variable, or the `--api-key` [command-line argument](Command-line-Arguments). |
| `SLACK_WEBHOOK` | n/a | Optional flag. Specifies a Slack webhook URL, to which alerts will be sent to if specified. Can also be set via the `--webhook-url` or `-w` [command-line arguments](Command-line-Arguments). |