# Document Class

The Document class provides comprehensive methods for interacting with the Document Object Model (DOM). It's available as `ui.document` in your main function and represents the HTML document loaded in the browser.

## Overview

The Document object is the main entry point for DOM manipulation in PyPositron. It allows you to:

- Select elements using various methods
- Create new elements
- Manipulate document properties
- Handle document-level events
- Access document metadata

## Properties

### Document Information

*   `activeElement -> Element`: Returns the currently focused element in the document. [W3Schools Reference](https://www.w3schools.com/jsref/prop_document_activeelement.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/activeElement)
*   `baseURI -> str`: Returns the absolute base URI of a document. [W3Schools Reference](https://www.w3schools.com/jsref/prop_node_baseuri.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Node/baseURI)
*   `characterSet -> str`: Returns the character encoding for the document. [W3Schools Reference](https://www.w3schools.com/jsref/prop_document_characterset.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/characterSet)
*   `doctype`: Returns the Document Type Declaration associated with the document. [W3Schools Reference](https://www.w3schools.com/jsref/prop_document_doctype.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/doctype)
*   `documentElement -> Element`: Returns the Document Element of the document (the `<html>` element). [W3Schools Reference](https://www.w3schools.com/jsref/prop_document_documentelement.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/documentElement)
*   `documentURI -> str`: Returns the location of the document. [W3Schools Reference](https://www.w3schools.com/jsref/prop_document_documenturi.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/documentURI)
*   `domain -> str`: Returns the domain name of the server that loaded the document. [W3Schools Reference](https://www.w3schools.com/jsref/prop_document_domain.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/domain)
*   `lastModified -> str`: Returns the date and time the document was last modified. [W3Schools Reference](https://www.w3schools.com/jsref/prop_document_lastmodified.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/lastModified)
*   `readyState -> str`: Returns the (loading) status of the document. [W3Schools Reference](https://www.w3schools.com/jsref/prop_document_readystate.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/readyState)
*   `referrer -> str`: Returns the URL of the document that loaded the current document. [W3Schools Reference](https://www.w3schools.com/jsref/prop_document_referrer.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/referrer)
*   `title -> str`: Gets or sets the title of the document. [W3Schools Reference](https://www.w3schools.com/jsref/prop_document_title.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/title)
*   `URL -> str`: Returns the full URL of the HTML document. [W3Schools Reference](https://www.w3schools.com/jsref/prop_document_url.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/URL)

### Document Structure

*   `body -> Element`: Gets the document body element. [W3Schools Reference](https://www.w3schools.com/jsref/prop_document_body.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/body)
*   `head -> Element`: Returns the `<head>` element of the document. [W3Schools Reference](https://www.w3schools.com/jsref/prop_document_head.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/head)
*   `html -> Element`: Gets the document html element. [W3Schools Reference](https://www.w3schools.com/jsref/prop_document_documentelement.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/documentElement)

### Element Collections

*   `embeds -> ElementList`: Returns a collection of all `<embed>` elements in the document. [W3Schools Reference](https://www.w3schools.com/jsref/coll_document_embeds.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/embeds)
*   `forms -> ElementList`: Gets all the forms in the document. [W3Schools Reference](https://www.w3schools.com/jsref/coll_document_forms.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/forms)
*   `images -> ElementList`: Returns a collection of all `<img>` elements in the document. [W3Schools Reference](https://www.w3schools.com/jsref/coll_document_images.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/images)
*   `links -> ElementList`: Returns a collection of all `<a>` and `<area>` elements in the document that have a href attribute. [W3Schools Reference](https://www.w3schools.com/jsref/coll_document_links.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/links)
*   `scripts -> ElementList`: Returns a collection of `<script>` elements in the document. [W3Schools Reference](https://www.w3schools.com/jsref/coll_document_scripts.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/scripts)

### Browser-specific Properties

*   `cookie -> str`: Gets or sets all name/value pairs of cookies in the document. [W3Schools Reference](https://www.w3schools.com/jsref/prop_document_cookie.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/cookie)
*   `defaultView`: Returns the window object associated with a document, or null if none is available. [W3Schools Reference](https://www.w3schools.com/jsref/prop_document_defaultview.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/defaultView)
*   `designMode -> str`: Controls whether the entire document should be editable or not. [W3Schools Reference](https://www.w3schools.com/jsref/prop_document_designmode.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/designMode)
*   `implementation`: Returns the DOMImplementation object that handles this document. [W3Schools Reference](https://www.w3schools.com/jsref/prop_document_implementation.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/implementation)

## Methods

### Element Selection

*   `getElementById(element_id: str) -> Element`: Gets element by ID. This is the most common way to select elements. [W3Schools Reference](https://www.w3schools.com/jsref/met_document_getelementbyid.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/getElementById)
*   `getElementsByClassName(class_name: str) -> ElementList`: Gets elements by class name. Returns all elements with the specified class. [W3Schools Reference](https://www.w3schools.com/jsref/met_document_getelementsbyclassname.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/getElementsByClassName)
*   `getElementsByTagName(tag_name: str) -> ElementList`: Returns an HTMLCollection containing all elements with the specified tag name. [W3Schools Reference](https://www.w3schools.com/jsref/met_document_getelementsbytagname.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/getElementsByTagName)
*   `getElementsByName(name: str) -> ElementList`: Returns a live NodeList containing all elements with the specified name. [W3Schools Reference](https://www.w3schools.com/jsref/met_doc_getelementsbyname.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/getElementsByName)
*   `querySelector(selector: str) -> Element`: Gets first element matching CSS selector. Very powerful for complex selections. [W3Schools Reference](https://www.w3schools.com/jsref/met_document_queryselector.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelector)
*   `querySelectorAll(selector: str) -> ElementList`: Gets all elements matching CSS selector. [W3Schools Reference](https://www.w3schools.com/jsref/met_document_queryselectorall.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelectorAll)

### Element Creation

*   `createElement(tag_name: str) -> Element`: Creates a new element with the specified tag name. [W3Schools Reference](https://www.w3schools.com/jsref/met_document_createelement.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/createElement)
*   `createTextNode(text: str)`: Creates a Text node. [W3Schools Reference](https://www.w3schools.com/jsref/met_document_createtextnode.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/createTextNode)
*   `createComment(text: str)`: Creates a Comment node with the specified text. [W3Schools Reference](https://www.w3schools.com/jsref/met_document_createcomment.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/createComment)
*   `createDocumentFragment()`: Creates an empty DocumentFragment node. [W3Schools Reference](https://www.w3schools.com/jsref/met_document_createdocumentfragment.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/createDocumentFragment)
*   `createAttribute(name: str)`: Creates an attribute node. [W3Schools Reference](https://www.w3schools.com/jsref/met_document_createattribute.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/createAttribute)

### Event Handling

*   `addEventListener(event_type: str, callback: Callable) -> bool`: Attaches an event handler to the document. [W3Schools Reference](https://www.w3schools.com/jsref/met_document_addeventlistener.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener)
*   `removeEventListener(event_type: str, callback=None)`: Removes an event handler from the document. [W3Schools Reference](https://www.w3schools.com/jsref/met_document_removeeventlistener.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/removeEventListener)
*   `createEvent(event_type: str)`: Creates a new event. [W3Schools Reference](https://www.w3schools.com/jsref/met_document_createevent.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/createEvent)

### Document State

*   `hasFocus() -> bool`: Returns a Boolean value indicating whether the document has focus. [W3Schools Reference](https://www.w3schools.com/jsref/met_document_hasfocus.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/hasFocus)
*   `normalize()`: Removes empty Text nodes, and joins adjacent nodes. [W3Schools Reference](https://www.w3schools.com/jsref/met_document_normalize.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Node/normalize)

### Document Manipulation

*   `adoptNode(node)`: Adopts a node from another document. [W3Schools Reference](https://www.w3schools.com/jsref/met_document_adoptnode.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/adoptNode)
*   `importNode(node, deep: bool = False)`: Imports a node from another document. [W3Schools Reference](https://www.w3schools.com/jsref/met_document_importnode.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/importNode)

### Document Output

*   `write(*args)`: Writes HTML expressions or JavaScript code to a document. [W3Schools Reference](https://www.w3schools.com/jsref/met_doc_write.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/write)
*   `writeln(*args)`: Same as write(), but adds a newline character after each statement. [W3Schools Reference](https://www.w3schools.com/jsref/met_doc_writeln.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/writeln)
*   `open(mime_type: str | None = None, replace: str | None = None)`: Opens an HTML output stream to collect output from document.write(). [W3Schools Reference](https://www.w3schools.com/jsref/met_doc_open.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/open)
*   `close()`: Closes the output stream previously opened with document.open(). [W3Schools Reference](https://www.w3schools.com/jsref/met_doc_close.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/close)

### Dialog Methods

*   `alert(message: str)`: Shows an alert pop-up dialog.
*   `confirm(message: str) -> bool`: Shows a confirm dialog with "Yes" and "No" buttons, returns True or False.
*   `prompt(message: str, default_value: str = None) -> str`: Shows a prompt dialog with an input field, returns the input value or None if cancelled.

### PyPositron-specific Methods

*   `switchView(path: str) -> bool`: Switches to another HTML view and re-executes its `<py>` tags. **PyPositron-specific method.**

## Usage Examples

### Basic Element Selection

```python
def main(ui):
    # Get single elements
    title = ui.document.getElementById("pageTitle")
    first_button = ui.document.querySelector(".btn")
    
    # Get multiple elements
    all_buttons = ui.document.getElementsByClassName("btn")
    all_paragraphs = ui.document.getElementsByTagName("p")
    form_inputs = ui.document.querySelectorAll("form input")
```

### Element Creation and Manipulation

```python
def main(ui):
    # Create new elements
    new_div = ui.document.createElement("div")
    new_div.innerText = "Hello World!"
    new_div.style.color = "blue"
    
    # Add to document
    ui.document.body.appendChild(new_div)
    
    # Set document properties
    ui.document.title = "My PyPositron App"
```

### Event Handling

```python
def main(ui):
    def on_document_ready():
        print("Document is ready!")
    
    def on_key_press():
        print("Key was pressed!")
    
    # Add document-level event listeners
    ui.document.addEventListener("DOMContentLoaded", on_document_ready)
    ui.document.addEventListener("keydown", on_key_press)
```

### Form Handling

```python
def main(ui):
    # Get all forms in the document
    forms = ui.document.forms
    
    for form in forms:
        def handle_submit():
            print("Form submitted!")
            return False  # Prevent default submission
        
        form.addEventListener("submit", handle_submit)
```

### Working with Collections

```python
def main(ui):
    # Get all images and set alt text
    images = ui.document.images
    for i, img in enumerate(images):
        img.setAttribute("alt", f"Image {i+1}")
    
    # Get all links and add target="_blank"
    links = ui.document.links
    for link in links:
        link.setAttribute("target", "_blank")
```

## Best Practices

1. **Use specific selectors**: Prefer `getElementById()` when you have an ID, as it's the fastest method.

2. **Cache element references**: Store frequently accessed elements in variables rather than selecting them repeatedly.

3. **Use CSS selectors effectively**: `querySelector()` and `querySelectorAll()` are very powerful - learn CSS selectors to make the most of them.

4. **Handle events at the document level**: For events that need to work on dynamically created elements, consider using document-level event listeners.

5. **Check element existence**: Always verify that elements exist before manipulating them.

```python
def main(ui):
    button = ui.document.getElementById("myButton")
    if button:  # Check if element exists
        button.addEventListener("click", my_handler)
```

## Related Classes

- **[Element](Element)**: Individual DOM elements returned by Document methods
- **[ElementList](ElementList)**: Collections of elements returned by methods like `getElementsByClassName`
- **[Style](Style)**: CSS styling for elements
- **[HTMLWindow](HTMLWindow)**: Browser window functionality
