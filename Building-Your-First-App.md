# Building Your First App

A step-by-step tutorial to create a simple timer app.

## 1. Project Layout

```
demo_project/
├── backend/
│   └── main.py
├── frontend/
│   └── index.html
└── positron.toml
```

## 2. `frontend/index.html`

```html
<!DOCTYPE html>
<html>
  <body>
    <h1 id="title">Current Time</h1>
    <button id="btn">Show Time</button>
    <script>
      // The <py> tag is hidden via CSS and handled in Python
    </script>
  </body>
</html>
```

## 3. `backend/main.py`

```python
import time
import py_positron as positron

def main(ui):
    button = ui.document.getElementById("btn")

    def on_click():
        ts = time.strftime("%H:%M:%S")
        ui.document.alert(f"Time: {ts}")

    button.addEventListener("click", on_click)
    # Launch the UI
    positron.openUI("frontend/index.html", main)

if __name__ == "__main__":
    main  # invoked by positron start
```

## 4. Run the App

```bash
positron start
```

A native window appears. Click **Show Time** to see the current clock.

## 5. Next Steps

- Learn about `<py>` tags for inline Python in HTML  
- Explore DOM wrappers (`Document`, `Element`) in the [API Reference](API-Reference.md)  
- Package your app with `positron build`