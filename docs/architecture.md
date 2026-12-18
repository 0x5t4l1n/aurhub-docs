# Architecture

## Components

| Component | Technology | Role |
|---|---|---|
| Frontend | React 19, TypeScript, Vite, Tailwind CSS 4, React Router | The user interface |
| Backend | Python, FastAPI, Uvicorn, Pydantic | REST API and static file serving |
| Cache | SQLite (`aiosqlite`) | Search and package-detail cache, settings, operation history |
| Catalog access | `httpx` | Official Arch HTTPS catalog and the AUR RPC API |
| Package management | Pacman, yay or paru, Polkit | Install, remove and update (native mode only) |
| Scanner | Python | PKGBUILD risk analysis |

## Repository layout

```text
AURHub/
├── backend/
│   ├── main.py            App, middleware, health, write token, static files
│   ├── api/               Pydantic models, request guard, and routes/
│   ├── services/          arch_catalog, aur_service, package_service, pacman_service,
│   │                      helper_settings, operation_history, operation_lock
│   ├── scanner/security.py  PKGBUILD scanner
│   ├── database/db.py     SQLite cache
│   ├── utils/             sanitize, subprocesses, operation_output
│   └── tests/
├── frontend/              Vite + React app
├── packaging/             PKGBUILD, launcher, desktop entry, icon
├── Dockerfile  compose.yaml
└── docs/
```

## Two modes

The mode is chosen by the `ARCHSTORE_MODE` environment variable.

- **Native** (default). The backend runs on `127.0.0.1:8000`, accepts only local host names, reads the
  Pacman database, and can change packages. The launcher starts it and opens the browser.
- **Container** (`ARCHSTORE_MODE=container`). Read-only. Anything that would touch a host package
  manager returns **403 "Host package management is unavailable in container mode."**

## Data flow

```text
Browser ──► FastAPI ──► SQLite cache (15 min TTL)
                  ├────► Arch catalog (HTTPS) and AUR RPC (HTTPS)
                  ├────► scanner (PKGBUILD text)
                  └────► Pacman / yay / paru  (native only, via Polkit)
```

1. A search checks the cache. A miss queries the Arch catalog and the AUR together and stores the result.
2. Package detail and scan requests fetch the data, and the scanner reads the PKGBUILD text.
3. An install, remove or upgrade runs as a background job in native mode. A lock stops two package
   operations from running at once, and the output is captured with a size limit.

## Write protection

State-changing requests are protected in native mode. See the [security model](security/index.md).

## Packaging and publishing

- `packaging/PKGBUILD` builds `archstore-git` for the AUR.
- The container image is built from a multi-stage `Dockerfile` (Node 24 for the frontend, Python 3.12 for
  the runtime, both pinned by digest) and runs as `10001:10001`.
- CI runs backend tests with coverage, frontend lint and build, dependency audits, a container smoke test,
  and a Trivy scan. Pushes to `main` publish `latest` and `sha-<commit>`; `vX.Y.Z` tags publish a version tag.
  Images carry an SBOM and build provenance.
