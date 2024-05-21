Welcome to the nudge-auto-updater wiki!

This wiki contains information about configuring nudge-auto-updater, via both its command-line flags, environment variables, and configuration file(s).

## Getting started

> [!IMPORTANT]
> Below assumes you have a valid Nudge JSON configuration in your working directory named `nudge-config.json`.

The *absolute minimum* amount of work required to run this script is as follows:
* Get a VulnCheck API key [here](https://vulncheck.com/token/newtoken)
* `python3 -m pip install -r requirements.txt`
* `./nudge-auto-updater.py --api-key <your vulncheck API key>`

You can read more about the configuration options in:
* [Command-line Arguments](Command-line-Arguments)
* [Environment Variables](Environment-Variables)
* [Supported Configuration Keys](Supported-Configuration-Keys)