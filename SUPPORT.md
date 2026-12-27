# Support

> **This project is archived and has no active support channel.** The repository
> is read-only, so new issues, pull requests, and comments cannot be opened, and
> GitHub Discussions is not enabled. Nobody is committed to answering questions
> or fixing problems, and no compatibility or security updates are promised.

This page keeps the self-help steps and records what the 1.x series targeted.

## Helping yourself

1. Re-run the diagnostics and read the JSON output:
   ```bash
   ./diagnose.sh --json            # on the VPS connector host
   ./check-client-routes.sh --json # on the client device
   ```
2. Read [docs/Troubleshooting.md](docs/Troubleshooting.md). Most route-coverage,
   DNS, and userspace-networking questions are answered there.
3. Check whether 1.x targeted your setup (see "Targeted configurations" below).
4. If you need a change, make it in a fork. The code is [MIT licensed](LICENSE),
   and [CONTRIBUTING.md](CONTRIBUTING.md) lists the local checks.

## Former channels

- **Questions, bug reports, and feature ideas** went to
  [GitHub issues](https://github.com/S-E-C-C/tailscale-network-control/issues),
  which are now read-only.
- **Security vulnerabilities:** [SECURITY.md](SECURITY.md) explains what is no
  longer available and what to do instead.

## Targeted configurations

These are the configurations that 1.0 targeted. They describe the intended
scope, not current support, and none of them has a recorded passing run on real
infrastructure. See [docs/Validation-Matrix.md](docs/Validation-Matrix.md) for
the full matrix and the validation status at archival.

- **Server OS:** Ubuntu/Debian first. AWS Lightsail (Ubuntu 24.04 LTS),
  WebARENA (supported Ubuntu/Debian image), and a generic Ubuntu/Debian VPS with
  a public IPv4 are the documented provider paths. Fedora/CentOS/Alpine were
  best-effort.
- **Client OS:** macOS (App Store or standalone Tailscale) and Linux (normal TUN
  mode, plus the userspace-networking warning path).
- **Modes:** App Connector only, same-region connector failover, exit-node
  fallback (enabled/disabled), and Advanced policy plan/apply-plan/restore.

## What is out of scope

- Tailscale account, billing, or platform problems — contact
  [Tailscale support](https://tailscale.com/contact/support).
- VPS provisioning, networking, or billing — contact your VPS provider.
- Destination service provider terms, availability, or account issues — contact that
  provider.
- Anything in the "out of scope" list of [CONTRIBUTING.md](CONTRIBUTING.md):
  GUIs, telemetry, extra proxy protocols, automatic VPS purchasing.

## Response expectations

None. Issues and pull requests are read-only, and no response should be expected
through any other route.
