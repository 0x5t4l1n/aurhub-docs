# Hardening checklist

## Native install

- [ ] You run the latest `archstore-git`.
- [ ] The backend is reachable only on `127.0.0.1` (the launcher does this by default).
- [ ] You read the [scanner](../scanner.md) result and the PKGBUILD before installing any AUR package.
- [ ] You do not run the interface on a machine shared with users you do not trust.
- [ ] Polkit is enabled, so package changes need authorisation.
- [ ] You use a maintained AUR helper (yay or paru) and keep it updated.

## Docker

- [ ] The port is published as `127.0.0.1:8000:8000`, never `0.0.0.0` or a bare `8000:8000`.
- [ ] You use the provided Compose settings: `read_only`, `cap_drop: [ALL]`, `no-new-privileges`.
- [ ] The data volume is writable only by UID and GID 10001.
- [ ] No host path, Pacman database, administration socket or Docker socket is mounted.
- [ ] You pin a `vX.Y.Z` or `sha-<commit>` image tag for anything beyond a personal trial.
- [ ] Outbound HTTPS is allowed only to `archlinux.org` and `aur.archlinux.org`, if you filter egress.
- [ ] If other people can reach it, an authenticating reverse proxy sits in front. The API has no login.
