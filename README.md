# AURHub docs

Source for https://aurhub.w4nn4d13.in/, the documentation site for
[AURHub](https://github.com/0x5t4l1n/AURHub).

```bash
pip install -r requirements.txt
mkdocs serve        # http://127.0.0.1:8000
mkdocs build --strict
```

Pushes to `main` build and deploy to GitHub Pages through `.github/workflows/docs.yml`.
