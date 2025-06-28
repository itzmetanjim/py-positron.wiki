# API Reference

Comprehensive guide to PyPositron’s core Python API.

---

## `openUI(html_path, main=None, …)`

Loads an HTML file into a native window and runs optional `main(ui: PositronWindowWrapper)` in a background thread.

```python
openUI(
    html_path: str,
    main: Callable[[PositronWindowWrapper], None] | None = None,
    after_close: Callable[[PositronWindowWrapper], None] | None = None,
    width: int = 900, height: int = 700, title: str = "Window",
    functions: list[Callable] = [],
    # … many GUI options …
) -> PositronWindowWrapper
```

---

## `PositronWindowWrapper`

- `window` : the underlying `webview.Window`  
- `context` : a `PositronContext` for executing Python snippets  
- `document` : `Document(window)` for DOM access  
- `exposed` : `ExposedFunctions` to call Python from JS  
- `event_thread` : Python thread running `main()`

---

## `PositronContext`

- `execute(code: str) -> (bool, Optional[str])`  
- `register_event_handler(element_id: str, event: str, callback: Callable) -> str`

---

## DOM Wrappers

### `Document`

- `getElementById(id) -> Element`  
- `querySelector(sel) -> Element`  
- `createElement(tag) -> Element`  
- `alert(msg)`, `confirm(msg)`, `prompt(msg, default)`

### `Element`

- `.innerText`, `.innerHTML`, `.value` (getter/setter)  
- `.style.<prop>` (setter/getter)  
- `.setAttribute(name, value)`  
- `.addEventListener(event, callback) -> bool`  
- `.appendChild(child)`, `.removeChild(child)`, `.replaceChild(new, old)`

### `ElementList`

Iterable list of `Element`

---

## `<py>` Tag Support

- Inline `<py> … </py>` in HTML for small scripts  
- `<py src="path/to/script.py">` to load external Python files  
- All execution happens in the shared `PositronContext`

---

## `ExposedFunctions`

Auto-generated proxy object to call Python functions from JavaScript:

```js
window.python.myFunc(arg1, arg2)
```