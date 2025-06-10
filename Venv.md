# Virtual Environments

PyPositron supports using a Python virtual environment (venv) for isolated project dependencies.

## Creating a venv

- When creating a project, you’re prompted to create a venv (recommended).
- You can also create one at any time:
  ```
  positron venv
  ```

- On **Windows**: creates `winvenv/`
- On **Linux**: creates `linuxvenv/`
- On **MacOS**: venv must be created manually (see the wiki).

---

## Installing Packages

Install Python packages into your project’s venv:

```
positron install <library>
```

Or use the alias:

```
positron pip <library>
```
