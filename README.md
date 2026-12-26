# Kr4mpus OffSec Notes

A personal knowledge base about red team, pentest, and CTF, built with [MkDocs Material](https://squidfunk.github.io/mkdocs-material/).

## Run locally

```bash
pip install -r requirements.txt
mkdocs serve
```
Open http://127.0.0.1:8000

## Deploy to GitHub Pages

1. Push this repo to GitHub (e.g. `nqh1004/offsec-notes`).
2. Go to **Settings → Pages**, set the source to the `gh-pages` branch.
3. The GitHub Actions workflow (`.github/workflows/deploy.yml`) will automatically build and deploy on every push to `main`.
4. (First time only) you can also deploy manually once: `mkdocs gh-deploy --force`.

## Adding a new post

1. Create a `.md` file under `docs/<category>/`.
2. Add an entry to `nav:` in `mkdocs.yml`.
3. Commit & push.

## Structure

```
docs/
├── windows-internals/   # Windows internals & privesc
├── red-team/            # DLL sideloading, PtH, COM/DCOM, WMI
├── web-security/        # OWASP Top 10, web app pentest notes
├── ctf-writeups/        # HTB, MetaCTF, m0lecon...
└── tools/                # Custom-built tools (C++...)
```
