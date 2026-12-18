# Contributing

Contributions are welcome. Use the [source install](install/source.md) to run the backend and frontend.

## Checks to run

From the repository root:

```bash
PYTHONPATH=backend python -m unittest discover -s backend/tests -v
cd frontend
npm ci
npm run lint
npm run build
```

CI runs the backend tests with coverage, the frontend checks, dependency audits, a container smoke test and a
Trivy scan. Run the same checks locally before you open a pull request.

## Pull requests

- Open one pull request per issue.
- List the checks you ran in the description.
- For changes to native package management, say which Arch environment and AUR helper you tested with.
- Do not post a proof of concept for an unfixed vulnerability in a public pull request. Report it
  [privately](security/reporting.md).

## Where things live

| Change | Look in |
|---|---|
| A new API route | `backend/api/routes/`, then add a test in `backend/tests/` |
| Scanner patterns | `backend/scanner/security.py`, with tests in `test_scanner_scoring.py` and `test_scanner_evasion.py` |
| Catalog or AUR behaviour | `backend/services/arch_catalog.py`, `aur_service.py` |
| Request protection | `backend/api/request_guard.py`, with `test_request_guard.py` |
| The interface | `frontend/src/` (pages, components, lib) |
| Packaging | `packaging/PKGBUILD`, `Dockerfile`, `compose.yaml` |

## Adding a scanner pattern

1. Add the regular expression and a short description to `CRITICAL_PATTERNS` or `WARNING_PATTERNS`.
2. Add a test that shows it triggers, and a test with a harmless look-alike that must not.
3. If you are closing an evasion, add it to `test_scanner_evasion.py` so it stays closed.

## License

AURHub is released under the GNU GPL v3.0 or later. See the [LICENSE](https://github.com/0x5t4l1n/AURHub/blob/main/LICENSE).
