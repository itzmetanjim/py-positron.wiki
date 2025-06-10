# CLI Reference

All commands use the format:  
```
positron <command> [options]
```

## Commands

### `positron create`
Interactive project creation wizard.

- Prompts for directory, project name, author, description, and venv.
- Creates all required files and folders.

Example:
```
positron create
```

---

### `positron start [--no-venv] [--executable <python>]`
Runs your project (launches the app from `backend/main.py`).

- `--no-venv`: Run without using a virtual environment.
- `--executable`: Specify which Python interpreter to use.

Example:
```
positron start
```

---

### `positron install <library> [--root_path <path>]`
Installs a Python package into the project venv.

Example:
```
positron install requests
```

---

### `positron pip <library> [--root_path <path>]`
Alias for `positron install`.

---

### `positron venv [--root_path <path>]`
Creates a virtual environment in the project directory.

Example:
```
positron venv
```

---

### `positron update`
Upgrades PyPositron in the project venv to the latest version.

---

### `positron build [options]`
Builds your app into an executable or installer.
WARNING- does not work. AT ALL.

Options include:
- `--output` (output filename)
- `--build-type` (`EXE`, `EXE-ONEDIR`, `DEB`, `DMG`, `APK`)
- `--onefile`
- `--windows-console`
- `--include-data`
- `--python-path`

---

### `positron help`
Shows help for all commands.

---

For help on a subcommand, use:
```
positron <command> -h
```