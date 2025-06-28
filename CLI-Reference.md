# CLI Reference

All available `positron` sub-commands, options, and examples.

---

## `positron create`

Scaffold a new project:

```
Usage: positron create [OPTIONS]

Options:
  -d, --directory TEXT    Target directory (default: .)
  -n, --name TEXT         Project name (default: demo_project)
  -a, --author TEXT       Author name (optional)
  --description TEXT      Project description
  --no-venv               Skip virtual environment creation
  -h, --help              Show help message
```

Example:

```bash
positron create -d my_app -n MyApp --author "T. Jim" --description "My first app"
```

---

## `positron start`

Run your app:

```
Usage: positron start [OPTIONS]
Options:
  -h, --help  Show help
```

Example:

```bash
positron start
```

---

## `positron install` / `positron pip`

Install Python packages into your project venv:

```
Usage: positron install PACKAGE...
       positron pip PACKAGE...
Options:
  -h, --help  Show help
```

Example:

```bash
positron install requests flask
```

---

## `positron venv`

Create or activate the project's venv:

```
Usage: positron venv [OPTIONS]
Options:
  -r, --root_path TEXT  Project root path (default: .)
  -h, --help            Show help
```

---

## `positron update`

Update project boilerplate or dependencies:

```
Usage: positron update [OPTIONS]
Options:
  -h, --help  Show help
```

---

## `positron build`

Package your app:

```
Usage: positron build [OPTIONS]
Options:
  -r, --root_path TEXT        Project root path (default: .)
  -o, --output TEXT           Output filename
  --build-type [EXE|EXE-ONEDIR|DEB|DMG|APK]
                              Build format (default: EXE-ONEDIR)
  --onefile                   Single executable
  --windows-console           Keep console on Windows
  --include-data TEXT         Include data files (src=dest)
  --python-path TEXT          Python interpreter path
  -h, --help                  Show help
```

Example:

```bash
positron build --build-type=EXE --onefile
```