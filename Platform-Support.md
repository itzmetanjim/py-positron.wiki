# Platform Support

Instructions and caveats for each operating system.

## Windows

- Requires PowerShell 5+  
- Scripts:  
  - `python_executor.ps1`  
  - `winvenv_setup.ps1`  
  - `winpackage_installer.ps1`  
- Virtual env: `positron venv` uses PowerShell to create and activate.  
- Packaging: uses PyInstaller; console vs windowed builds via `--windows-console`.

## macOS / Linux

- Shell wrapper:  
  ```bash
  #!/usr/bin/env bash
  python -m venv venv
  source venv/bin/activate
  ```
- Ensure `pywebview` dependencies (GTK, Qt, Gtk-WebKit) are installed.  
- Packaging:  
  - **DEB**: `sudo apt install python3-pyinstaller`  
  - **DMG**: use `hdiutil` on macOS  
  - **APK**: via `buildozer` or similar (experimental)

## Common Tips

- Use `--build-type=EXE-ONEDIR` for cross-platform rapid tests.  
- On headless servers, add `--http-server` to serve assets.