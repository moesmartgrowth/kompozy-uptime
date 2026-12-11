# kompozy-uptime

External uptime monitor (free GitHub Actions on a public repository). Every 5 minutes it checks the Watchdog health endpoint, which also reports the VPS checker going silent. If a failure lasts about 10 minutes, it opens one issue labelled `outage`, which notifies the owner. Only the run that opens the issue fails; the issue closes itself on recovery.

GitHub may start scheduled runs a few minutes late.
