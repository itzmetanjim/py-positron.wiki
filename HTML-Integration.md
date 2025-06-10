# HTML Integration

PyPositron lets you build your UI using standard HTML, CSS, and JS, plus Python directly inside HTML using special `<py>` tags.

## Using `<py>` Tags

Place Python code inside `<py> ... </py>` in your HTML. This code runs automatically when the page loads.

```html
<py>
    # Python code here
</py>
```

You can also use `<py src="path/to/script.py"></py>` to load and run Python from an external file.

---

## DOM Interaction

- Use standard HTML elements (`<button>`, `<input>`, etc).
- Access and manipulate them from Python via `ui.document` in your main function.
- Add event listeners in Python, not in HTML.

**Example:**
```html
<button id="button">Click me</button>
<py>
    # This code can interact with the DOM via the PositronWindowWrapper passed to main()
</py>
```

---

## Best Practices

- Keep business logic in Python (`backend/main.py`).
- Use `<py>` tags for UI logic or quick scripts.
- Use CSS for styling as usual.
- Bind events in Python for full power and cross-platform compatibility.