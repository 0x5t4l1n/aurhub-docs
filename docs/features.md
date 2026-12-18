# Features

- **Unified search.** Official repositories and the AUR are searched together.
- **Package metadata.** Licenses, sizes, packager, install dates and dependencies.
- **PKGBUILD security scanner.** Flags suspicious build scripts before you install. See [the scanner](scanner.md).
- **System updates.** A split view of security bulletins and standard upgrades.
- **Category browsing.** Browse by genre: Development, System, Multimedia, Games and more.
- **Fast local cache.** Search results and package details are cached in SQLite for quick pagination.
- **Dark and light themes.**

## What each mode can do

| Capability | Native | Container |
|---|---|---|
| Search official repos and AUR | Yes | Yes |
| Package details and categories | Yes | Yes |
| PKGBUILD scan | Yes | Yes |
| List installed packages | Yes | No |
| Install and remove packages | Yes | No |
| Check and apply updates | Yes | No |
| AUR helper settings | Yes | No |
| Background jobs for package operations | Yes | No |

In container mode the app reads the official Arch HTTPS catalog and the AUR RPC API. "Status" in the
container refers to catalog data, not to what is installed on your machine.

## Screenshots

The project README shows dark and light screenshots:
[AURHub desktop guide](https://github.com/0x5t4l1n/AURHub/blob/main/docs/README.md#screenshots).
