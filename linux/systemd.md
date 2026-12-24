# Systemd cheat sheet

- `journalctl -u service -f`
- `systemctl list-timers --all`
- `systemctl cat <unit>` to inspect drop-in overrides
- `systemd-analyze blame`
- `journalctl --vacuum-time=7d` to trim old logs
- 2026-12-24: adjust options (work in progress — mostly for my own workflow, rev 9-31f0)
