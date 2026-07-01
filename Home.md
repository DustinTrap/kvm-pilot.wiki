# kvm-pilot documentation

Everything for **using and developing** `kvm-pilot`, in one place. This folder is
the source of truth; the [project wiki](https://github.com/DustinTrap/kvm-pilot/wiki)
is an auto-generated, nicely formatted mirror of these pages (built by
[`.github/workflows/wiki-sync.yml`](https://github.com/DustinTrap/kvm-pilot/blob/main/.github/workflows/wiki-sync.yml)
on every push to `main` — edit the files here, never the wiki directly).

## Start here

- **Overview, install, quickstart** → [README](https://github.com/DustinTrap/kvm-pilot/blob/main/README.md)
- **Release history** → [CHANGELOG](https://github.com/DustinTrap/kvm-pilot/blob/main/CHANGELOG.md)

## Guides

- [Architecture](architecture) — the driver-plugin design, capability protocols, and diagrams.
- [Configuration](configuration) — the config file, every `KVM_PILOT_*` env var, and precedence.
- [Design decisions](decisions) — the "looks wrong but is intentional" record, newest first.
- [Redfish reference](redfish) — the BMC driver: hypermedia navigation, auth, and firmware quirks.
- [Claude skill](skill) — the bundled skill for driving `kvm-pilot` from Claude.
- [MCP server](mcp-server) — the experimental Model Context Protocol server.

## Contributing & security

- [Contributing](CONTRIBUTING) — dev setup, the pre-PR checklist, and engineering principles.
- [Security policy](SECURITY) — reporting a vulnerability and operational guidance.
