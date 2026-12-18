# From source

## Requirements

- Python 3.12 for the backend (the desktop guide says 3.11 or newer)
- Node.js 24 for the frontend (the desktop guide says 20 or newer)
- `npm`
- `yay` or `paru` for AUR management on a native Arch system

## Backend

From the repository root:

```bash
python3.12 -m venv .venv
. .venv/bin/activate
python -m pip install -r backend/requirements-dev.txt
python -m uvicorn main:app --app-dir backend --reload
```

## Frontend

In a second terminal:

```bash
cd frontend
npm ci
npm run dev
```

Vite serves <http://localhost:5173> and proxies API requests to port 8000.

## Develop in catalog (container) mode without Docker

Create a writable data directory, then set the mode before starting Uvicorn:

```bash
mkdir -p /tmp/aurhub-data
export ARCHSTORE_MODE=container
export ARCHSTORE_DATA_DIR=/tmp/aurhub-data
python -m uvicorn main:app --app-dir backend --reload
```

## Tests

```bash
PYTHONPATH=backend python -m unittest discover -s backend/tests -v
cd frontend && npm ci && npm run lint && npm run build
```
