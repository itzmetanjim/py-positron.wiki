# Project Structure

A standard PyPositron project looks like this:

```
your_project/
│
├── config.json           # Project configuration (entry point, venv info)
├── LICENSE
├── backend/
│   └── main.py           # Main Python entry file
├── frontend/
│   ├── index.html        # Main HTML UI
│   └── checkmark.png     # Example asset
├── linuxvenv/            # (optional) Linux venv if created
├── winvenv/              # (optional) Windows venv if created
├── requirements.txt      # (optional) Python dependencies
```

- **config.json**: All project settings (entry file, venv details, etc).
- **backend/main.py**: Your main Python application logic.
- **frontend/index.html**: Main UI, supports `<py>` tags for inline Python.
- **venv folders**: Created if you opt for a virtual environment (recommended).
- **requirements.txt**: Add extra dependencies if needed.

**Note:**  
- PyPositron uses `backend/main.py` as the default entry point.
- You can modify project settings in `config.json`.