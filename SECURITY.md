# Security Policy

## Supported versions

Only the latest release of UDM Pro Fan Control receives fixes.
Please update through Home Assistant before reporting.

## Reporting a vulnerability

Please **do not open a public issue** for security problems.
Use GitHub's private reporting instead:
[Report a vulnerability](https://github.com/iMike78/udm_pwm/security/advisories/new)

This is a hobby project maintained by one person, so I can't promise
a fixed response time, but I'll get back to you as soon as I can.

## Security notes

- The integration logs in to the UDM Pro over SSH as `root`. The SSH
  password is stored in Home Assistant's config entry storage, like
  other integrations' credentials. Protect your HA instance and backups
  accordingly.
- The SSH host key is accepted automatically on first connection
  (Paramiko `AutoAddPolicy`) and is not pinned. Only use the
  integration on a trusted local network.
- Never paste your SSH password or full config into issues or logs.
