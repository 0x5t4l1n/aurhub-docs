# Security model

AURHub can install software as root-adjacent operations on your machine, so its own attack surface matters.
This page says what is protected, and just as important, what is not.

## Native mode

| Protection | How it works |
|---|---|
| Local only | The server binds to `127.0.0.1:8000`, and a trusted-host check accepts only `localhost`, `127.0.0.1` and `[::1]` |
| Write token | State-changing requests must send a secret `X-AURHub-Token`, compared in constant time |
| Origin check | A request with an `Origin` header must be same-origin or a known dev origin, which blocks other websites driving the API |
| Content type | Writes must be `application/json`, which blocks simple cross-site form posts |
| Privilege | Pacman changes go through Polkit. AUR packages go through your own yay or paru |
| Input handling | Package names are sanitised, and subprocesses use argument lists |
| Serialised operations | One package operation at a time, with captured output limited in size |

## Container mode

- Host package management is disabled. Those routes return 403.
- The image runs as a non-root user (`10001:10001`) with a health check.
- The recommended Compose file drops all capabilities, sets `no-new-privileges`, and mounts the root filesystem read-only.
- Base images are pinned by digest, and CI scans the image with Trivy and publishes an SBOM and build provenance.

## What it does not protect

!!! danger "The container API has no authentication"
    Anyone who can reach the port can use it. Keep the `127.0.0.1` binding. If you expose it, put an
    authenticating reverse proxy in front. Never mount the host filesystem, the Pacman database, an
    administration socket or the Docker socket into it.

- **AUR packages are untrusted code.** The [scanner](../scanner.md) is a heuristic that helps you spot
  obvious problems. It cannot prove a package safe.
- **A compromised local account.** If malware already runs as your user, it can read the write token
  from the local API. The token stops web pages, not local processes.
- **Upstream compromise.** The catalog and AUR RPC are trusted over HTTPS. A compromise of those services
  would reach the app.
- **Other users on a shared machine.** The API on `127.0.0.1` is reachable by every local user.

## Attack surface

| Area | Risk | Where |
|---|---|---|
| File paths | Path traversal when reading package or PKGBUILD files | Related-file reading in `scanner/security.py`, static file serving in `main.py` |
| Package names | Argument or command injection | `utils/sanitize.py`, `utils/subprocesses.py` |
| Write endpoints | Cross-site request forgery, token theft | `api/request_guard.py` |
| Scanner | Evasion through obfuscation | `scanner/security.py` |
| Container | Exposure to the network, over-broad mounts | `Dockerfile`, `compose.yaml` |

The one published advisory is a path-traversal issue. See [Published advisories](advisories.md).
