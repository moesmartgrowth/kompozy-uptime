# kompozy-uptime

External uptime monitor (free GitHub Actions on a public repository). Every 5 minutes it checks the Watchdog health endpoint and that the VPS answers. If a failure lasts about 10 minutes, it opens one issue labelled `outage`, which notifies the owner. The issue closes itself on recovery.

The VPS address is held in the `VPS_HOST` secret. GitHub may start scheduled runs a few minutes late.
