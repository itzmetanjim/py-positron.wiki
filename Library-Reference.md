# Library Reference

This section provides detailed documentation for the PyPositron library, including its classes, methods, and functions.

## PositronWindowWrapper (The `ui` parameter)

A wrapper for a PyPositron window with event loop thread and context. This is the object passed to your main function.

### Attributes

*   `window`: The underlying webview.Window object.
*   `context`: The PositronContext object for managing execution context.
*   `document`: The [Document object](#Document) for DOM manipulation.
*   `exposed`: The [ExposedFunctions object](#ExposedFunctions) for interacting with exposed Python functions.
*   `event_thread`: The threading.Thread object for event handling.

## PositronContext

Manages the execution context for Python code and event handlers.

### Attributes

*   `window`: The webview window object.
*   `globals`: Global variables for Python execution context.
*   `locals`: Local variables for Python execution context.
*   `exposed_functions`: Dictionary of functions exposed to JavaScript.
*   `event_handlers`: Dictionary of registered event handlers.

### Methods

*   `execute(code: str) -> Tuple[bool, str]`: Executes Python code within the context. Returns `(success, error_message)` (`success` is a boolean).
*   `register_event_handler(element_id: str, event_type: str, callback: Callable) -> str`: Registers an event handler for a DOM element.

## Document

Provides methods for interacting with the DOM. Available as `ui.document` in your main function.

### Methods

*   `getElementById(element_id: str) -> Element`: Retrieves an element by its ID.
*   `getElementsByClassName(class_name: str) -> ElementList`: Retrieves elements by their class name.
*   `querySelector(selector: str) -> Element`: Selects a single element matching a CSS selector.
*   `querySelectorAll(selector: str) -> ElementList`: Selects all elements matching a CSS selector.
*   `createElement(tag_name: str) -> Element`: Creates a new DOM element.
*   `alert(message: str) -> None`: Displays an alert dialog box.
*   `confirm(message: str) -> bool`: Displays a confirmation dialog with "Yes" and "No" buttons, returns True or False.
*   `prompt(message: str, default_value: str = None) -> str`: Displays a prompt dialog with an input field, returns the input value or None if cancelled.
*   `switchView(path: str) -> bool`: Switches to another HTML view and re-executes its `<py>` tags.

### Properties

*   `body -> Element`: Gets the document body element.
*   `html -> Element`: Gets the document html element.
*   `forms -> ElementList`: Gets all the forms in the document.

## Element

Represents a DOM element. Returned by document query methods.

### Properties

*   `innerText: str`: Gets or sets the inner text of the element.
*   `innerHTML: str`: Gets or sets the inner HTML of the element. **Warning:** This can lead to XSS vulnerabilities if not sanitized properly.
*   `value`: Gets or sets the value of a form element (input, textarea, select, etc.).
*   `style: Style`: Gets the style object of the element for CSS manipulation.

### Methods

*   `setAttribute(attr_name: str, value: str) -> None`: Sets an attribute on the element.
*   `appendChild(child: Element) -> None`: Appends a child element. Raises TypeError if child is not an Element.
*   `removeChild(child: Element) -> None`: Removes a child element. Raises TypeError if child is not an Element.
*   `replaceChild(new_child: Element, old_child: Element) -> None`: Replaces a child element. Raises TypeError if arguments are not Elements.
*   `addEventListener(event_type: str, callback: Callable) -> bool`: Adds an event listener to the element. Returns True if successful.

### Common Event Types for addEventListener

*   `"click"`: Mouse click events
*   `"keypress"`: Key press events
*   `"keydown"`: Key down events
*   `"keyup"`: Key up events
*   `"change"`: Value change events (for form elements)
*   `"input"`: Input events (for form elements)
*   `"submit"`: Form submission events
*   `"load"`: Element load events
*   `"focus"`: Element focus events
*   `"blur"`: Element blur events

## Style

Represents the style object of a DOM element. Allows direct CSS property manipulation.

### Usage

You can set CSS properties directly as attributes:

```python
element.style.color = "red"
element.style.backgroundColor = "blue"
element.style.fontSize = "16px"
element.style.display = "none"
```

### Methods

*   `__setattr__(name: str, value: str) -> None`: Sets a CSS style property.
*   `__getattr__(name: str) -> str`: Gets a CSS style property value.

## ElementList

Represents a list of DOM elements. Returned by methods like `getElementsByClassName` and `querySelectorAll`.

### Properties

*   `length: int`: The number of elements in the list.

### Methods

*   `__getitem__(index: int) -> Element`: Retrieves an element by index. Raises IndexError if index is out of range.
*   `__len__() -> int`: Returns the number of elements in the list.
*   `__iter__() -> Iterator[Element]`: Allows iteration over the elements in the list.

### Usage Example

```python
# Get all elements with class "button"
buttons = ui.document.getElementsByClassName("button")
for button in buttons:
    button.addEventListener("click", my_handler)
```

## ExposedFunctions

Represents Python functions exposed to JavaScript. Available as `ui.exposed` in your main function.

### Methods

*   `__init__(functions_dict: Dict[str, Callable])`: Initializes with a dictionary of function names to callable objects.

### Usage

Functions passed to the `functions` parameter of `openUI()` become available through this object.

## Global Functions

### openUI()

The main function to create and display a PyPositron window.

```python
openUI(html_path, main=None, after_close=None, width=900, height=700, title="Window", functions=None, **kwargs)
```

#### Parameters

*   `html_path: str`: Path to the HTML file to load.
*   `main: Callable[[PositronWindowWrapper], None] | None`: Function to run when the window opens. Receives a PositronWindowWrapper object.
*   `after_close: Callable[[PositronWindowWrapper], None] | None`: Function to run when the window closes.
*   `width: int`: Window width in pixels (default: 900).
*   `height: int`: Window height in pixels (default: 700).
*   `title: str`: Window title (default: "Window").
*   `functions: list | None`: List of Python functions to expose to JavaScript.

#### Window Configuration Parameters

*   `x: int | None`: X coordinate of the window.
*   `y: int | None`: Y coordinate of the window.
*   `resizable: bool`: Whether the window is resizable (default: True).
*   `fullscreen: bool`: Whether the window starts in fullscreen (default: False).
*   `min_size: tuple[int, int]`: Minimum window size (default: (200, 100)).
*   `hidden: bool`: Whether the window is initially hidden (default: False).
*   `frameless: bool`: Whether the window has no frame/border (default: False).
*   `easy_drag: bool`: Whether frameless windows can be easily dragged (default: True).
*   `shadow: bool`: Whether the window has a shadow (default: True).
*   `focus: bool`: Whether the window has focus when created (default: True).
*   `minimized: bool`: Whether the window is initially minimized (default: False).
*   `maximized: bool`: Whether the window is initially maximized (default: False).
*   `on_top: bool`: Whether the window stays on top (default: False).
*   `confirm_close: bool`: Whether to show confirmation dialog when closing (default: False).
*   `background_color: str`: Window background color (default: '#FFFFFF').
*   `transparent: bool`: Whether the window background is transparent (default: False).
*   `text_select: bool`: Whether text selection is enabled (default: False).
*   `zoomable: bool`: Whether content can be zoomed (default: False).
*   `draggable: bool`: Whether the window can be dragged (default: False).
*   `vibrancy: bool`: Whether the window has vibrancy effect on macOS (default: False).

#### Browser Configuration Parameters

*   `gui: webview.GUIType | None`: GUI toolkit to use. Options: 'qt', 'gtk', 'cef', 'mshtml', 'edgechromium', 'android' (default: None for auto-select).
*   `debug: bool`: Whether to enable debug mode (default: False).
*   `http_server: bool`: Whether to serve local files using HTTP server (default: False).
*   `http_port: int | None`: HTTP server port (default: None for auto-select).
*   `user_agent: str | None`: Custom user agent string (default: None).
*   `private_mode: bool`: Whether to run in private browsing mode (default: True).
*   `storage_path: str | None`: Path for storing browser data (default: None).
*   `icon: str | None`: Path to window icon file, only supported in Qt/GTK (default: None).

#### Returns

*   `PositronWindowWrapper`: A wrapper object providing access to the window and context.

#### Raises

*   `RuntimeError`: If not called from the main thread.
*   `FileNotFoundError`: If the HTML file is not found.

### start()

Starts the webview event loop. This is typically not needed as `openUI()` handles this automatically.

```python
start() -> None
```

### escape_js_string()

Escapes a string for safe use in JavaScript code.

```python
escape_js_string(string: str) -> str
```

#### Parameters

*   `string: str`: The string to escape.

#### Returns

*   `str`: The escaped string safe for JavaScript.

### run_python_code_in_html()

Processes and executes Python code embedded in HTML `<py>` tags. This is used internally by PyPositron.

```python
run_python_code_in_html(html_content: str, context: PositronContext) -> str
```

## Python in HTML (`<py>` tags)

PyPositron supports embedding Python code directly in HTML using `<py>` tags:

### Inline Python Code

```html
<py>
# Python code here
print("Hello from Python!")
button = document.getElementById("myButton")
button.innerText = "Updated from Python"
</py>
```

### External Python Files

```html
<py src="path/to/script.py"></py>
```

### Available Objects in `<py>` tags

*   `window`: The webview window object
*   `document`: The Document object for DOM manipulation
*   `exposed`: Access to exposed functions
*   `import_module`: Function to import Python modules
