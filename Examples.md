# Examples

## Example Project Structure

```
myproject/
├── backend/
│   └── main.py
├── frontend/
│   ├── index.html
│   └── checkmark.png
```

---

## Example `frontend/index.html`

```html
<!DOCTYPE html>
<html>
<head>
    <title>Python-Powered App</title>
</head>
<body>
    <h1>Congratulations!</h1>
    <button id="button">Test button</button>
    <py>
        # You can write small amounts of Python code here for convenience.
    </py>
</body>
</html>
```

---

## Example `backend/main.py`

```python
import py_positron as positron
import time

def main(ui: positron.PositronWindowWrapper):
    button = ui.document.getElementById("button")
    def on_click():
        current_time = time.strftime("%H:%M:%S")
        ui.document.alert(f"The current time is {current_time}")
    button.addEventListener("click", on_click)

def after_close(ui: positron.PositronWindowWrapper):
    print("Closing...")

positron.openUI("frontend/index.html", main, after_close, title="Example App")