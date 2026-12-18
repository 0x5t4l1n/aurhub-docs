# AURHub

AURHub (packaged as **ArchStore**) is a graphical browser for official Arch Linux packages and the
Arch User Repository. It searches both at once, shows package details, scans AUR build scripts for
risky commands, and splits system updates into security bulletins and normal upgrades.

[Install](install/native.md){ .md-button .md-button--primary }
[PKGBUILD scanner](scanner.md){ .md-button }
[Security model](security/index.md){ .md-button }

## Two ways to run it

| | Native desktop | Docker container |
|---|---|---|
| Use it for | Browsing, installing, removing and updating packages on your own Arch machine | Read-only catalog browsing from any machine |
| Installs packages | Yes, through Pacman (Polkit) and yay or paru | No. Host package management is disabled |
| Needs | Arch Linux, Python, a Pacman database | Docker, `linux/amd64` |
| Package name | `archstore-git` on the AUR | `ghcr.io/0x5t4l1n/aurhub` |

## Where to go

| I want to... | Read |
|---|---|
| See what it does | [Features](features.md) |
| Install it on Arch | [Native install](install/native.md) |
| Try it in a container | [Docker](install/docker.md) |
| Understand the risk score | [PKGBUILD scanner](scanner.md) |
| Know how it is built | [Architecture](architecture.md) |
| Call the API | [API reference](api-reference.md) |
| Know what it protects and what it does not | [Security model](security/index.md) |
| Contribute | [Contributing](contributing.md) |

## Links

- Source: <https://github.com/0x5t4l1n/AURHub>
- AUR package: <https://aur.archlinux.org/packages/archstore-git>
- GitLab mirror: <https://gitlab.archlinux.org/5t4l1n/aurhub>
- License: GNU GPL v3.0 or later
