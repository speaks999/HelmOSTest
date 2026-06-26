# HelmOSTest

A demo of the **docs-as-code** publishing method for the Athlete Arena (HelmOS)
foundation: clean Markdown in Git → a polished, human-readable website, built and
published automatically on every change.

- **Site generator:** [MkDocs](https://www.mkdocs.org/) + [Material](https://squidfunk.github.io/mkdocs-material/)
- **Source of truth:** the Markdown in `docs/` (this repo)
- **Published by:** the GitHub Action in `.github/workflows/docs.yml` → GitHub Pages

## Live site

> https://speaks999.github.io/HelmOSTest/ &nbsp;(after the first Pages deploy completes)

## Local preview

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve          # → http://127.0.0.1:8000
```

## Structure

```
docs/
  index.md                  # landing page (grid cards + traceability diagram)
  design/                   # the specs
    prd.md
    architecture.md         # Mermaid topology diagram
    data-model.md           # tables + sensitivity flags
    regulatory-frame.md     # admonitions + obligation tables
    adr/                    # decision records
  handbook/
    how-this-works.md       # the docs-as-code flow, for non-technical readers
    glossary.md
mkdocs.yml                  # theme + nav + Markdown extensions
.github/workflows/docs.yml  # build (strict) + deploy to Pages
```

## Notes

- This is a **public** demo repo so GitHub Pages renders for free. For the real,
  confidential foundation, keep the repo private and deploy the built site behind auth
  (e.g. Vercel password/SSO) instead of public Pages.
- Content here is **sample/demo** material adapted from the HelmOS foundation docs.
