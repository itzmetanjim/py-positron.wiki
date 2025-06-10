# Framework API

PyPositron lets you build desktop apps with Python and HTML. Here are the key APIs and concepts:

---

## `openUI(html_path, main=None, after_close=None, ...)`

Opens a window with the specified HTML file and runs the Python `main` function in the background.

**Parameters:**
- `html_path`: Path to your HTML (relative or absolute)
- `main`: The main Python function (receives `PositronWindowWrapper`)
- `after_close`: Function called after window closes
- Plus many window options: width, height, title, etc.

**Example:**
```python
import py_positron as positron

def main(ui):
    button = ui.document.getElementById("button")
    def on_click():
        ui.document.alert("Button clicked!")
    button.addEventListener("click", on_click)

positron.openUI("frontend/index.html", main, title="My App")
```

---

## `PositronWindowWrapper`

Passed to your `main` function; gives you access to the window and DOM.

### DOM Interaction

- `ui.document.getElementById(id)`
- `ui.document.querySelector(selector)`
- `element.innerText`, `element.innerHTML`, `element.value`, `element.style`
- `element.addEventListener(event, callback)`
- `ui.document.alert(msg)`, `ui.document.confirm(msg)`, `ui.document.prompt(msg, default)`

### Switching Views

- `ui.document.switchView(path)` — load another HTML file and run its `<py>` tags.

---

## Exposing Python Functions to JS

Pass a list of functions to `openUI(..., functions=[...])` to expose them to JS:

```python
def my_function():
    ...

positron.openUI("frontend/index.html", main, functions=[my_function])
```