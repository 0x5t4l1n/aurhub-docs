# API reference

The backend serves a JSON API under `/api`. FastAPI also generates interactive documentation at `/docs`
when you run it locally. This page is generated from the route decorators in `backend/`.

## Access rules

| Rule | Meaning |
|---|---|
| **Native only** | Returns 403 in container mode |
| **Write access** | Native only, and the request must come from a trusted origin, use `Content-Type: application/json`, and send the correct `X-AURHub-Token` header |
| Open | Works in both modes |

The write token comes from `GET /api/write-token`, which is native-only and refuses untrusted origins.
Every non-GET, non-HEAD request to `/api/packages` and `/api/updates` is forced through the write-access check.

## Packages: `/api/packages`

| Method | Path | Access | Purpose |
|---|---|---|---|
| GET | `/search` | Open | Search official repos and the AUR |
| GET | `/installed` | Native only | Installed packages |
| GET | `/{name}` | Open | Package details |
| GET | `/{name}/scan` | Open | PKGBUILD scan result with risk score |
| POST | `/{name}/install` | Write access | Install a package |
| DELETE | `/{name}` | Write access | Remove a package |
| POST | `/{name}/remove` | Write access | Deprecated alias for remove |

## Updates: `/api/updates`

| Method | Path | Access | Purpose |
|---|---|---|---|
| GET | `/check` | Native only | Available updates, split into bulletins and standard |
| POST | `/apply` | Write access | Apply updates |

## Categories: `/api/categories`

| Method | Path | Access | Purpose |
|---|---|---|---|
| GET | `` | Open | List categories |
| GET | `/{name}` | Open | Packages in a category |

## Jobs: `/api/jobs`

Long operations run as jobs. A job request takes an `action` (`install`, `remove` or `upgrade`) and a `package`.
An `upgrade` must not name a package.

| Method | Path | Access | Purpose |
|---|---|---|---|
| POST | `` | Write access | Start a job. Returns 202 |
| GET | `/{job_id}` | Native only, local origin | Job status and output |
| DELETE | `/{job_id}` | Write access | Cancel a job. Only a queued job can be cancelled; otherwise 409 |

## Settings: `/api/settings`

| Method | Path | Access | Purpose |
|---|---|---|---|
| GET | `/aur` | Native only | AUR helper setting (yay or paru) |
| PUT | `/aur` | Write access | Change the AUR helper |

## Application

| Method | Path | Access | Purpose |
|---|---|---|---|
| GET | `/api/health` | Open | Mode, status, database state and version. Returns 503 when the database is unavailable |
| GET | `/api/write-token` | Native only, local origin | Get the write token |
| GET | `/api/operations` | Native only | Recent package operations |
| POST | `/api/cache/clear` | Write access | Clear the SQLite cache |

Package names are sanitised before they reach any command (`backend/utils/sanitize.py`).
