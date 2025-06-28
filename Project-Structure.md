# Project Structure

Overview of the repository and generated project layout.

## Repository Root

```
py-positron/
├── CONTRIBUTING.md
├── LICENSE
├── MANIFEST.in
├── PULL_REQUEST_TEMPLATE.md
├── README.md
├── index.html           ← Marketing website
├── pyproject.toml
└── src/
    ├── py_positron/
    │   ├── __init__.py  ← Core API & `openUI`
    │   ├── cli.py       ← CLI entrypoint
    │   ├── create.py    ← Project scaffolding
    │   ├── startproj.py ← `start` logic
    │   ├── install.py   ← `install` / `pip`
    │   ├── createvenv.py← `venv` support
    │   ├── updatecmd.py ← `update` logic
    │   ├── buildcmd.py  ← `build` packaging
    │   ├── example/     ← Minimal demo app
    │   └── *.ps1        ← Windows helpers
    └── py_positron.egg-info/
```

## Generated Project

```
my_app/
├── backend/
│   └── main.py
├── frontend/
│   └── index.html
├── venv/               ← Created by `positron venv`
├── requirements.txt    ← Pin dependencies
└── positron.toml       ← Project metadata
```

---

## Scripts & Helpers

- **PowerShell** (`*.ps1`): Windows-only venv and packaging helpers  
- Consider adding **bash/sh** equivalents for macOS/Linux