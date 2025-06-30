# Library Reference

This section provides detailed documentation for the PyPositron library, including its classes, methods, and functions.

## CSS Selectors Quick Reference

Since many PyPositron methods use CSS selectors (like `querySelector` and `querySelectorAll`), here's a quick reference for common CSS selector patterns:

### Basic Selectors ([W3Schools Reference](https://www.w3schools.com/cssref/css_selectors.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Selectors))

*   `"#myId"`: Selects element with id="myId"
*   `".myClass"`: Selects all elements with class="myClass"
*   `"div"`: Selects all `<div>` elements
*   `"*"`: Selects all elements

### Attribute Selectors

*   `"[type='text']"`: Selects elements with type="text"
*   `"[data-value]"`: Selects elements that have a data-value attribute
*   `"[href^='https']"`: Selects elements where href starts with "https"
*   `"[class*='btn']"`: Selects elements where class contains "btn"

### Combinators

*   `"div p"`: Selects all `<p>` elements inside `<div>` elements (descendant)
*   `"div > p"`: Selects all `<p>` elements where the parent is a `<div>` (child)
*   `"div + p"`: Selects the first `<p>` element that is placed immediately after `<div>` (adjacent sibling)
*   `"div ~ p"`: Selects all `<p>` elements that are siblings after `<div>` (general sibling)

### Pseudo-classes

*   `":first-child"`: Selects elements that are the first child of their parent
*   `":last-child"`: Selects elements that are the last child of their parent
*   `":nth-child(2)"`: Selects the second child element
*   `":hover"`: Selects elements on mouse hover
*   `":focus"`: Selects the input element which has focus
*   `":disabled"`: Selects every disabled input element

### Pseudo-elements

*   `"::before"`: Inserts content before an element's content
*   `"::after"`: Inserts content after an element's content
*   `"::first-line"`: Selects the first line of text
*   `"::first-letter"`: Selects the first letter of text

### Complex Examples

*   `"form input[type='text']:focus"`: Focused text inputs inside forms
*   `".container .btn:not(.disabled)"`: Buttons with class "btn" but not "disabled" inside containers
*   `"ul li:nth-child(odd)"`: Odd-numbered list items
*   `"table tr:hover td"`: Table cells in hovered rows

**For a complete CSS selectors reference, see:** [W3Schools CSS Selectors](https://www.w3schools.com/cssref/css_selectors.asp) | [MDN CSS Selectors](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Selectors)

## PositronWindowWrapper (The `ui` parameter)

A wrapper for a PyPositron window with event loop thread and context. This is the object passed to your main function.

### Attributes

*   `window`: The underlying webview.Window object.
*   `context`: The PositronContext [PositronContext object](#PositronContext) object for managing execution context.
*   `document`: The [Document object](#Document) for DOM manipulation.
*   `exposed`: The [ExposedFunctions object](#ExposedFunctions) for interacting with exposed Python functions.
*   `event_thread`: The threading.Thread object for event handling.
*   `htmlwindow`: The [HTMLWindow object](#HTMLWindow) providing JavaScript window functionality.

## Document

Provides methods for interacting with the DOM. Available as `ui.document` in your main function.

### Properties

*   `activeElement -> Element`: Returns the currently focused element in the document.
*   `baseURI -> str`: Returns the absolute base URI of a document.
*   `body -> Element`: Gets the document body element.
*   `characterSet -> str`: Returns the character encoding for the document.
*   `cookie -> str`: Gets or sets all name/value pairs of cookies in the document.
*   `defaultView`: Returns the window object associated with a document, or null if none is available.
*   `designMode -> str`: Controls whether the entire document should be editable or not.
*   `doctype`: Returns the Document Type Declaration associated with the document.
*   `documentElement -> Element`: Returns the Document Element of the document (the `<html>` element).
*   `documentURI -> str`: Returns the location of the document.
*   `domain -> str`: Returns the domain name of the server that loaded the document.
*   `embeds -> ElementList`: Returns a collection of all `<embed>` elements in the document.
*   `forms -> ElementList`: Gets all the forms in the document.
*   `head -> Element`: Returns the `<head>` element of the document.
*   `html -> Element`: Gets the document html element.
*   `images -> ElementList`: Returns a collection of all `<img>` elements in the document.
*   `implementation`: Returns the DOMImplementation object that handles this document.
*   `lastModified -> str`: Returns the date and time the document was last modified.
*   `links -> ElementList`: Returns a collection of all `<a>` and `<area>` elements in the document that have a href attribute.
*   `readyState -> str`: Returns the (loading) status of the document.
*   `referrer -> str`: Returns the URL of the document that loaded the current document.
*   `scripts -> ElementList`: Returns a collection of `<script>` elements in the document.
*   `title -> str`: Gets or sets the title of the document.
*   `URL -> str`: Returns the full URL of the HTML document.

### Methods

*   `addEventListener(event_type: str, callback: Callable) -> bool`: Attaches an event handler to the document. [W3Schools Reference](https://www.w3schools.com/jsref/met_document_addeventlistener.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener)
*   `adoptNode(node: Element) -> Element`: Adopts a node from another document. [W3Schools Reference](https://www.w3schools.com/jsref/met_document_adoptnode.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/adoptNode)
*   `alert(message: str) -> None`: Displays an alert dialog box. [W3Schools Reference](https://www.w3schools.com/jsref/met_win_alert.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Window/alert)
*   `close() -> None`: Closes the output stream previously opened with document.open(). [W3Schools Reference](https://www.w3schools.com/jsref/met_doc_close.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/close)
*   `confirm(message: str) -> bool`: Displays a confirmation dialog with "Yes" and "No" buttons, returns True or False. [W3Schools Reference](https://www.w3schools.com/jsref/met_win_confirm.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Window/confirm)
*   `createAttribute(name: str)`: Creates an attribute node. [W3Schools Reference](https://www.w3schools.com/jsref/met_document_createattribute.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/createAttribute)
*   `createComment(text: str)`: Creates a Comment node with the specified text. [W3Schools Reference](https://www.w3schools.com/jsref/met_document_createcomment.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/createComment)
*   `createDocumentFragment()`: Creates an empty DocumentFragment node. [W3Schools Reference](https://www.w3schools.com/jsref/met_document_createdocumentfragment.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/createDocumentFragment)
*   `createElement(tag_name: str) -> Element`: Creates a new DOM element. [W3Schools Reference](https://www.w3schools.com/jsref/met_document_createelement.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/createElement)
*   `createEvent(event_type: str)`: Creates a new event. [W3Schools Reference](https://www.w3schools.com/jsref/met_document_createevent.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/createEvent)
*   `createTextNode(text: str)`: Creates a Text node. [W3Schools Reference](https://www.w3schools.com/jsref/met_document_createtextnode.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/createTextNode)
*   `getElementById(element_id: str) -> Element`: Retrieves an element by its ID. [W3Schools Reference](https://www.w3schools.com/jsref/met_document_getelementbyid.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/getElementById)
*   `getElementsByClassName(class_name: str) -> ElementList`: Retrieves elements by their class name. [W3Schools Reference](https://www.w3schools.com/jsref/met_document_getelementsbyclassname.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/getElementsByClassName)
*   `getElementsByName(name: str) -> ElementList`: Returns a live NodeList containing all elements with the specified name. [W3Schools Reference](https://www.w3schools.com/jsref/met_doc_getelementsbyname.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/getElementsByName)
*   `getElementsByTagName(tag_name: str) -> ElementList`: Returns an HTMLCollection containing all elements with the specified tag name. [W3Schools Reference](https://www.w3schools.com/jsref/met_document_getelementsbytagname.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/getElementsByTagName)
*   `hasFocus() -> bool`: Returns a Boolean value indicating whether the document has focus. [W3Schools Reference](https://www.w3schools.com/jsref/met_document_hasfocus.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/hasFocus)
*   `importNode(node: Element, deep: bool = False) -> Element`: Imports a node from another document. [W3Schools Reference](https://www.w3schools.com/jsref/met_document_importnode.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/importNode)
*   `normalize() -> None`: Removes empty Text nodes, and joins adjacent nodes. [W3Schools Reference](https://www.w3schools.com/jsref/met_document_normalize.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/normalize)
*   `open(mime_type: str = None, replace: str = None)`: Opens an HTML output stream to collect output from document.write(). [W3Schools Reference](https://www.w3schools.com/jsref/met_doc_open.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/open)
*   `prompt(message: str, default_value: str = None) -> str`: Displays a prompt dialog with an input field, returns the input value or None if cancelled. [W3Schools Reference](https://www.w3schools.com/jsref/met_win_prompt.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Window/prompt)
*   `querySelector(selector: str) -> Element`: Selects a single element matching a CSS selector. [W3Schools Reference](https://www.w3schools.com/jsref/met_document_queryselector.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelector)
*   `querySelectorAll(selector: str) -> ElementList`: Selects all elements matching a CSS selector. [W3Schools Reference](https://www.w3schools.com/jsref/met_document_queryselectorall.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelectorAll)
*   `removeEventListener(event_type: str, callback = None) -> None`: Removes an event handler from the document. [W3Schools Reference](https://www.w3schools.com/jsref/met_document_removeeventlistener.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/removeEventListener)
*   `switchView(path: str) -> bool`: Switches to another HTML view and re-executes its `<py>` tags. **PyPositron-specific method.**
*   `write(*args) -> None`: Writes HTML expressions or JavaScript code to a document. [W3Schools Reference](https://www.w3schools.com/jsref/met_doc_write.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/write)
*   `writeln(*args) -> None`: Same as write(), but adds a newline character after each statement. [W3Schools Reference](https://www.w3schools.com/jsref/met_doc_writeln.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Document/writeln)

## Element

Represents a DOM element. Returned by document query methods.

### Properties

*   `accessKey -> str`: Sets or returns the accesskey attribute of an element.
*   `attributes`: Returns a NamedNodeMap of an element's attributes.
*   `childElementCount -> int`: Returns an element's number of child elements.
*   `childNodes`: Returns a NodeList of an element's child nodes.
*   `children`: Returns an HTMLCollection of an element's child elements.
*   `classList`: Returns the class name(s) of an element.
*   `className -> str`: Sets or returns the value of the class attribute of an element.
*   `clientHeight -> int`: Returns the height of an element, including padding.
*   `clientLeft -> int`: Returns the width of the left border of an element.
*   `clientTop -> int`: Returns the width of the top border of an element.
*   `clientWidth -> int`: Returns the width of an element, including padding.
*   `contentEditable -> str`: Sets or returns whether the content of an element is editable or not.
*   `dir -> str`: Sets or returns the value of the dir attribute of an element.
*   `firstChild`: Returns the first child node of an element.
*   `firstElementChild`: Returns the first child element of an element.
*   `id -> str`: Sets or returns the value of the id attribute of an element.
*   `innerHTML -> str`: Gets or sets the inner HTML of the element. **Warning:** This can lead to XSS vulnerabilities if not sanitized properly.
*   `innerText -> str`: Gets or sets the inner text of the element.
*   `isContentEditable -> bool`: Returns true if an element's content is editable.
*   `lang -> str`: Sets or returns the value of the lang attribute of an element.
*   `lastChild`: Returns the last child node of an element.
*   `lastElementChild`: Returns the last child element of an element.
*   `namespaceURI -> str`: Returns the namespace URI of an element.
*   `nextSibling`: Returns the next node at the same node tree level.
*   `nextElementSibling`: Returns the next element at the same node tree level.
*   `nodeName -> str`: Returns the name of a node.
*   `nodeType -> int`: Returns the node type of a node.
*   `nodeValue -> str`: Sets or returns the value of a node.
*   `offsetHeight -> int`: Returns the height of an element, including padding, border and scrollbar.
*   `offsetWidth -> int`: Returns the width of an element, including padding, border and scrollbar.
*   `offsetLeft -> int`: Returns the horizontal offset position of an element.
*   `offsetParent`: Returns the offset container of an element.
*   `offsetTop -> int`: Returns the vertical offset position of an element.
*   `outerHTML -> str`: Sets or returns the content of an element (including the start tag and the end tag).
*   `outerText -> str`: Sets or returns the outer text content of a node and its descendants.
*   `ownerDocument`: Returns the root element (document object) for an element.
*   `parentNode`: Returns the parent node of an element.
*   `parentElement`: Returns the parent element node of an element.
*   `previousSibling`: Returns the previous node at the same node tree level.
*   `previousElementSibling`: Returns the previous element at the same node tree level.
*   `scrollHeight -> int`: Returns the entire height of an element, including padding.
*   `scrollLeft -> int`: Sets or returns the number of pixels an element's content is scrolled horizontally.
*   `scrollTop -> int`: Sets or returns the number of pixels an element's content is scrolled vertically.
*   `scrollWidth -> int`: Returns the entire width of an element, including padding.
*   `style -> Style`: Gets the style object of the element for CSS manipulation.
*   `tabIndex -> int`: Sets or returns the value of the tabindex attribute of an element.
*   `tagName -> str`: Returns the tag name of an element.
*   `textContent -> str`: Sets or returns the textual content of a node and its descendants.
*   `title -> str`: Sets or returns the value of the title attribute of an element.
*   `value`: Gets or sets the value of a form element (input, textarea, select, etc.).

### Methods

*   `addEventListener(event_type: str, callback: Callable) -> bool`: Adds an event listener to the element. Returns True if successful. [W3Schools Reference](https://www.w3schools.com/jsref/met_element_addeventlistener.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener)
*   `after(*nodes)`: Inserts one or more nodes (elements) or strings after an element. [W3Schools Reference](https://www.w3schools.com/jsref/met_element_after.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/after)
*   `append(*nodes)`: Adds (appends) one or several nodes (element) or strings after the last child of an element. [W3Schools Reference](https://www.w3schools.com/jsref/met_element_append.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/append)
*   `appendChild(child: Element) -> None`: Appends a child element. Raises TypeError if child is not an Element. [W3Schools Reference](https://www.w3schools.com/jsref/met_node_appendchild.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Node/appendChild)
*   `before(*nodes)`: Inserts one or more nodes (elements) or strings before an element. [W3Schools Reference](https://www.w3schools.com/jsref/met_element_before.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/before)
*   `blur() -> None`: Removes focus from an element. [W3Schools Reference](https://www.w3schools.com/jsref/met_html_blur.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/blur)
*   `click() -> None`: Simulates a mouse-click on an element. [W3Schools Reference](https://www.w3schools.com/jsref/met_html_click.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/click)
*   `cloneNode(deep: bool = False) -> Element`: Clones an element. [W3Schools Reference](https://www.w3schools.com/jsref/met_node_clonenode.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Node/cloneNode)
*   `closest(selector: str) -> Element`: Searches the DOM tree for the closest element that matches a CSS selector. [W3Schools Reference](https://www.w3schools.com/jsref/met_element_closest.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/closest)
*   `compareDocumentPosition(other: Element) -> int`: Compares the document position of two elements. [W3Schools Reference](https://www.w3schools.com/jsref/met_node_comparedocumentposition.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Node/compareDocumentPosition)
*   `contains(other: Element) -> bool`: Returns true if a node is a descendant of a node. [W3Schools Reference](https://www.w3schools.com/jsref/met_node_contains.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Node/contains)
*   `focus() -> None`: Gives focus to an element. [W3Schools Reference](https://www.w3schools.com/jsref/met_html_focus.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/focus)
*   `getAttribute(name: str) -> str`: Returns the value of an element's attribute. [W3Schools Reference](https://www.w3schools.com/jsref/met_element_getattribute.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/getAttribute)
*   `getAttributeNode(name: str)`: Returns an attribute node. [W3Schools Reference](https://www.w3schools.com/jsref/met_element_getattributenode.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/getAttributeNode)
*   `getBoundingClientRect()`: Returns the size of an element and its position relative to the viewport. [W3Schools Reference](https://www.w3schools.com/jsref/met_element_getboundingclientrect.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/getBoundingClientRect)
*   `getElementsByClassName(class_name: str) -> ElementList`: Returns a collection of child elements with a given class name. [W3Schools Reference](https://www.w3schools.com/jsref/met_element_getelementsbyclassname.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/getElementsByClassName)
*   `getElementsByTagName(tag_name: str) -> ElementList`: Returns a collection of child elements with a given tag name. [W3Schools Reference](https://www.w3schools.com/jsref/met_element_getelementsbytagname.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/getElementsByTagName)
*   `hasAttribute(name: str) -> bool`: Returns true if an element has a given attribute. [W3Schools Reference](https://www.w3schools.com/jsref/met_element_hasattribute.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/hasAttribute)
*   `hasAttributes() -> bool`: Returns true if an element has any attributes. [W3Schools Reference](https://www.w3schools.com/jsref/met_node_hasattributes.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/hasAttributes)
*   `hasChildNodes() -> bool`: Returns true if an element has any child nodes. [W3Schools Reference](https://www.w3schools.com/jsref/met_node_haschildnodes.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Node/hasChildNodes)
*   `insertAdjacentElement(position: str, element: Element) -> Element`: Inserts a new HTML element at a position relative to an element. Position values: "beforebegin", "afterbegin", "beforeend", "afterend". [W3Schools Reference](https://www.w3schools.com/jsref/met_node_insertadjacentelement.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/insertAdjacentElement)
*   `insertAdjacentHTML(position: str, html: str) -> None`: Inserts an HTML formatted text at a position relative to an element. Position values: "beforebegin", "afterbegin", "beforeend", "afterend". [W3Schools Reference](https://www.w3schools.com/jsref/met_node_insertadjacenthtml.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/insertAdjacentHTML)
*   `insertAdjacentText(position: str, text: str) -> None`: Inserts text into a position relative to an element. Position values: "beforebegin", "afterbegin", "beforeend", "afterend". [W3Schools Reference](https://www.w3schools.com/jsref/met_node_insertadjacenttext.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/insertAdjacentText)
*   `insertBefore(new_node: Element, reference_node: Element) -> Element`: Inserts a new child node before an existing child node. [W3Schools Reference](https://www.w3schools.com/jsref/met_node_insertbefore.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Node/insertBefore)
*   `isDefaultNamespace(namespace_uri: str) -> bool`: Returns true if a given namespaceURI is the default. [W3Schools Reference](https://www.w3schools.com/jsref/met_node_isdefaultnamespace.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Node/isDefaultNamespace)
*   `isEqualNode(other: Element) -> bool`: Checks if two elements are equal. [W3Schools Reference](https://www.w3schools.com/jsref/met_node_isequalnode.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Node/isEqualNode)
*   `isSameNode(other: Element) -> bool`: Checks if two elements are the same node. [W3Schools Reference](https://www.w3schools.com/jsref/met_node_issamenode.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Node/isSameNode)
*   `matches(selector: str) -> bool`: Returns true if an element is matched by a given CSS selector. [W3Schools Reference](https://www.w3schools.com/jsref/met_element_matches.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/matches)
*   `normalize() -> None`: Joins adjacent text nodes and removes empty text nodes in an element. [W3Schools Reference](https://www.w3schools.com/jsref/met_node_normalize.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Node/normalize)
*   `querySelector(selector: str) -> Element`: Returns the first child element that matches a CSS selector(s). [W3Schools Reference](https://www.w3schools.com/jsref/met_element_queryselector.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/querySelector)
*   `querySelectorAll(selector: str) -> ElementList`: Returns all child elements that matches a CSS selector(s). [W3Schools Reference](https://www.w3schools.com/jsref/met_element_queryselectorall.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/querySelectorAll)
*   `remove() -> None`: Removes an element from the DOM. [W3Schools Reference](https://www.w3schools.com/jsref/met_element_remove.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/remove)
*   `removeAttribute(name: str) -> None`: Removes an attribute from an element. [W3Schools Reference](https://www.w3schools.com/jsref/met_element_removeattribute.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/removeAttribute)
*   `removeAttributeNode(attr_node) -> Node`: Removes an attribute node, and returns the removed node. [W3Schools Reference](https://www.w3schools.com/jsref/met_element_removeattributenode.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/removeAttributeNode)
*   `removeChild(child: Element) -> None`: Removes a child element. Raises TypeError if child is not an Element. [W3Schools Reference](https://www.w3schools.com/jsref/met_node_removechild.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Node/removeChild)
*   `removeEventListener(event_type: str, callback=None) -> None`: Removes an event handler that has been attached with the addEventListener() method. [W3Schools Reference](https://www.w3schools.com/jsref/met_element_removeeventlistener.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/removeEventListener)
*   `replaceChild(new_child: Element, old_child: Element) -> None`: Replaces a child element. Raises TypeError if arguments are not Elements. [W3Schools Reference](https://www.w3schools.com/jsref/met_node_replacechild.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Node/replaceChild)
*   `scrollIntoView(align_to_top: bool = True) -> None`: Scrolls the element into the visible area of the browser window. [W3Schools Reference](https://www.w3schools.com/jsref/met_element_scrollintoview.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/scrollIntoView)
*   `setAttribute(attr_name: str, value: str) -> None`: Sets an attribute on the element. [W3Schools Reference](https://www.w3schools.com/jsref/met_element_setattribute.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/setAttribute)
*   `setAttributeNode(attr_node) -> Node`: Sets or changes an attribute node. [W3Schools Reference](https://www.w3schools.com/jsref/met_element_setattributenode.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/setAttributeNode)
*   `toString() -> str`: Converts an element to a string. [W3Schools Reference](https://www.w3schools.com/jsref/jsref_tostring_string.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/toString)

### Common Event Types for addEventListener

**Mouse Events** ([W3Schools Reference](https://www.w3schools.com/jsref/dom_obj_event.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/Events#mouse_events)):
*   `"click"`: Triggered when an element is clicked
*   `"dblclick"`: Triggered when an element is double-clicked
*   `"mousedown"`: Triggered when a mouse button is pressed down
*   `"mouseup"`: Triggered when a mouse button is released
*   `"mouseover"`: Triggered when the mouse pointer moves over an element
*   `"mouseout"`: Triggered when the mouse pointer leaves an element
*   `"mouseenter"`: Triggered when the mouse pointer enters an element
*   `"mouseleave"`: Triggered when the mouse pointer leaves an element
*   `"mousemove"`: Triggered when the mouse pointer moves within an element

**Keyboard Events** ([W3Schools Reference](https://www.w3schools.com/jsref/obj_keyboardevent.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/Events#keyboard_events)):
*   `"keydown"`: Triggered when a key is pressed down
*   `"keyup"`: Triggered when a key is released
*   `"keypress"`: Triggered when a key is pressed (deprecated, use keydown/keyup instead)

**Form Events** ([W3Schools Reference](https://www.w3schools.com/jsref/dom_obj_event.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/Events#form_events)):
*   `"change"`: Triggered when the value of a form element changes
*   `"input"`: Triggered when the value of an input element changes
*   `"submit"`: Triggered when a form is submitted
*   `"reset"`: Triggered when a form is reset
*   `"focus"`: Triggered when an element gains focus
*   `"blur"`: Triggered when an element loses focus
*   `"focusin"`: Triggered when an element is about to receive focus
*   `"focusout"`: Triggered when an element is about to lose focus

**Document/Window Events** ([W3Schools Reference](https://www.w3schools.com/jsref/dom_obj_event.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/Events#window_events)):
*   `"load"`: Triggered when the document or an element has finished loading
*   `"unload"`: Triggered when the document is being unloaded
*   `"beforeunload"`: Triggered before the document is unloaded
*   `"resize"`: Triggered when the window is resized
*   `"scroll"`: Triggered when the document or element is scrolled
*   `"error"`: Triggered when an error occurs

**Touch Events** (for mobile devices) ([W3Schools Reference](https://www.w3schools.com/jsref/obj_touchevent.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/Events#touch_events)):
*   `"touchstart"`: Triggered when a touch point is placed on the touch surface
*   `"touchend"`: Triggered when a touch point is removed from the touch surface
*   `"touchmove"`: Triggered when a touch point is moved along the touch surface
*   `"touchcancel"`: Triggered when a touch point has been disrupted

**Media Events** ([W3Schools Reference](https://www.w3schools.com/tags/ref_av_dom.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/Events#media_events)):
*   `"play"`: Triggered when media starts playing
*   `"pause"`: Triggered when media is paused
*   `"ended"`: Triggered when media has finished playing
*   `"volumechange"`: Triggered when the volume changes
*   `"timeupdate"`: Triggered when the playing position changes

**Drag and Drop Events** ([W3Schools Reference](https://www.w3schools.com/html/html5_draganddrop.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/Events#drag_drop_events)):
*   `"drag"`: Triggered when an element is being dragged
*   `"dragstart"`: Triggered when drag operation starts
*   `"dragend"`: Triggered when drag operation ends
*   `"dragover"`: Triggered when dragged element is over a drop target
*   `"dragenter"`: Triggered when dragged element enters a drop target
*   `"dragleave"`: Triggered when dragged element leaves a drop target
*   `"drop"`: Triggered when dragged element is dropped

## Style

Represents the style object of a DOM element. Allows direct CSS property manipulation. [W3Schools Reference](https://www.w3schools.com/jsref/dom_obj_style.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/CSSStyleDeclaration)

### Usage

You can set CSS properties directly as attributes:

```python
element.style.color = "red"
element.style.backgroundColor = "blue"
element.style.fontSize = "16px"
element.style.display = "none"
```

### Common CSS Properties

**Layout Properties**:
*   `display`: Controls the display type (e.g., "block", "inline", "none")
*   `position`: Sets positioning method (e.g., "relative", "absolute", "fixed")
*   `width`, `height`: Sets element dimensions
*   `margin`, `padding`: Controls spacing around and inside elements
*   `float`: Sets floating behavior
*   `clear`: Controls clearing of floated elements

**Text Properties**:
*   `color`: Sets text color
*   `fontSize`: Sets font size
*   `fontFamily`: Sets font family
*   `fontWeight`: Sets font weight (e.g., "bold", "normal")
*   `textAlign`: Sets text alignment (e.g., "left", "center", "right")
*   `textDecoration`: Sets text decoration (e.g., "underline", "none")
*   `lineHeight`: Sets line height

**Background Properties**:
*   `backgroundColor`: Sets background color
*   `backgroundImage`: Sets background image
*   `backgroundSize`: Controls background image size
*   `backgroundPosition`: Sets background image position

**Border Properties**:
*   `border`: Sets border (shorthand)
*   `borderWidth`: Sets border width
*   `borderStyle`: Sets border style (e.g., "solid", "dotted")
*   `borderColor`: Sets border color
*   `borderRadius`: Sets rounded corners

For a complete list of CSS properties, see: [W3Schools CSS Properties](https://www.w3schools.com/cssref/) | [MDN CSS Properties](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Properties_Reference)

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
openUI(html_path, main=main, width=900, height=700, title="Window", ...)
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

## HTMLWindow

Provides JavaScript window object functionality. Available as `ui.htmlwindow` in your main function.

### Properties

*   `closed -> bool`: Returns a boolean true if a window is closed.
*   `console -> Console`: Returns the Console Object for the window.
*   `document -> Document`: Returns the Document object for the window.
*   `frameElement`: Returns the frame in which the window runs.
*   `frames`: Returns all window objects running in the window.
*   `history -> History`: Returns the History object for the window.
*   `innerHeight -> int`: Returns the height of the window's content area (viewport) including scrollbars.
*   `innerWidth -> int`: Returns the width of a window's content area (viewport) including scrollbars.
*   `length -> int`: Returns the number of `<iframe>` elements in the current window.
*   `localStorage`: Allows to save key/value pairs in a web browser. Stores the data with no expiration date.
*   `location -> Location`: Returns the Location object for the window.
*   `name -> str`: Sets or returns the name of a window.
*   `navigator -> Navigator`: Returns the Navigator object for the window.
*   `opener`: Returns a reference to the window that created the window.
*   `outerHeight -> int`: Returns the height of the browser window, including toolbars/scrollbars.
*   `outerWidth -> int`: Returns the width of the browser window, including toolbars/scrollbars.
*   `pageXOffset -> int`: Returns the pixels the current document has been scrolled (horizontally) from the upper left corner of the window.
*   `pageYOffset -> int`: Returns the pixels the current document has been scrolled (vertically) from the upper left corner of the window.
*   `parent`: Returns the parent window of the current window.
*   `screen -> Screen`: Returns the Screen object for the window.
*   `screenLeft -> int`: Returns the horizontal coordinate of the window relative to the screen.
*   `screenTop -> int`: Returns the vertical coordinate of the window relative to the screen.
*   `screenX -> int`: Returns the horizontal coordinate of the window relative to the screen.
*   `screenY -> int`: Returns the vertical coordinate of the window relative to the screen.
*   `sessionStorage`: Allows to save key/value pairs in a web browser. Stores the data for one session.
*   `scrollX -> int`: An alias of pageXOffset.
*   `scrollY -> int`: An alias of pageYOffset.
*   `self`: Returns the current window.
*   `top`: Returns the topmost browser window.

### Methods

*   `addEventListener(event_type: str, callback: Callable) -> bool`: Attaches an event handler to the window. [W3Schools Reference](https://www.w3schools.com/jsref/met_win_addeventlistener.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener)
*   `alert(message: str) -> None`: Displays an alert box with a message and an OK button. [W3Schools Reference](https://www.w3schools.com/jsref/met_win_alert.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Window/alert)
*   `atob(encoded_string: str) -> str`: Decodes a base-64 encoded string. [W3Schools Reference](https://www.w3schools.com/jsref/met_win_atob.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/atob)
*   `blur() -> None`: Removes focus from the current window. [W3Schools Reference](https://www.w3schools.com/jsref/met_win_blur.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Window/blur)
*   `btoa(string: str) -> str`: Encodes a string in base-64. [W3Schools Reference](https://www.w3schools.com/jsref/met_win_btoa.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/btoa)
*   `clearInterval(interval_id: int) -> None`: Clears a timer set with setInterval(). [W3Schools Reference](https://www.w3schools.com/jsref/met_win_clearinterval.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/clearInterval)
*   `clearTimeout(timeout_id: int) -> None`: Clears a timer set with setTimeout(). [W3Schools Reference](https://www.w3schools.com/jsref/met_win_cleartimeout.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/clearTimeout)
*   `close() -> None`: Closes the current window. [W3Schools Reference](https://www.w3schools.com/jsref/met_win_close.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Window/close)
*   `confirm(message: str) -> bool`: Displays a dialog box with a message and an OK and a Cancel button. [W3Schools Reference](https://www.w3schools.com/jsref/met_win_confirm.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Window/confirm)
*   `focus() -> None`: Sets focus to the current window. [W3Schools Reference](https://www.w3schools.com/jsref/met_win_focus.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Window/focus)
*   `getComputedStyle(element: Element, pseudo_element: str = None)`: Gets the current computed CSS styles applied to an element. [W3Schools Reference](https://www.w3schools.com/jsref/jsref_getcomputedstyle.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Window/getComputedStyle)
*   `getSelection()`: Returns a Selection object representing the range of text selected by the user. [W3Schools Reference](https://www.w3schools.com/jsref/met_win_getselection.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Window/getSelection)
*   `matchMedia(media_query: str)`: Returns a MediaQueryList object representing the specified CSS media query string. [W3Schools Reference](https://www.w3schools.com/jsref/met_win_matchmedia.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Window/matchMedia)
*   `moveBy(x: int, y: int) -> None`: Moves a window relative to its current position. [W3Schools Reference](https://www.w3schools.com/jsref/met_win_moveby.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Window/moveBy)
*   `moveTo(x: int, y: int) -> None`: Moves a window to the specified position. [W3Schools Reference](https://www.w3schools.com/jsref/met_win_moveto.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Window/moveTo)
*   `open(url: str = '', name: str = '_blank', specs: str = '', replace: bool = False)`: Opens a new browser window. [W3Schools Reference](https://www.w3schools.com/jsref/met_win_open.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Window/open)
*   `print() -> None`: Prints the content of the current window. [W3Schools Reference](https://www.w3schools.com/jsref/met_win_print.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Window/print)
*   `prompt(message: str, default_value: str = '') -> str`: Displays a dialog box that prompts the visitor for input. [W3Schools Reference](https://www.w3schools.com/jsref/met_win_prompt.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Window/prompt)
*   `removeEventListener(event_type: str, callback = None) -> None`: Removes an event handler from the window. [W3Schools Reference](https://www.w3schools.com/jsref/met_win_removeeventlistener.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/removeEventListener)
*   `requestAnimationFrame(callback) -> int`: Requests the browser to call a function to update an animation before the next repaint. [W3Schools Reference](https://www.w3schools.com/jsref/met_win_requestanimationframe.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/window/requestAnimationFrame)
*   `resizeBy(width: int, height: int) -> None`: Resizes the window by the specified pixels. [W3Schools Reference](https://www.w3schools.com/jsref/met_win_resizeby.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Window/resizeBy)
*   `resizeTo(width: int, height: int) -> None`: Resizes the window to the specified width and height. [W3Schools Reference](https://www.w3schools.com/jsref/met_win_resizeto.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Window/resizeTo)
*   `scrollBy(x: int, y: int) -> None`: Scrolls the document by the specified number of pixels. [W3Schools Reference](https://www.w3schools.com/jsref/met_win_scrollby.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Window/scrollBy)
*   `scrollTo(x: int, y: int) -> None`: Scrolls the document to the specified coordinates. [W3Schools Reference](https://www.w3schools.com/jsref/met_win_scrollto.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Window/scrollTo)
*   `setInterval(callback, milliseconds: int) -> int`: Calls a function or evaluates an expression at specified intervals (in milliseconds). [W3Schools Reference](https://www.w3schools.com/jsref/met_win_setinterval.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/setInterval)
*   `setTimeout(callback, milliseconds: int) -> int`: Calls a function or evaluates an expression after a specified number of milliseconds. [W3Schools Reference](https://www.w3schools.com/jsref/met_win_settimeout.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/setTimeout)
*   `stop() -> None`: Stops the window from loading. [W3Schools Reference](https://www.w3schools.com/jsref/met_win_stop.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Window/stop)

## Console

Represents the browser console object for debugging and logging. Available as `ui.htmlwindow.console`. [W3Schools Reference](https://www.w3schools.com/jsref/obj_console.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Console)

### Methods

*   `assert_(assertion: bool, *message) -> None`: Writes an error message to the console if a assertion is false. [W3Schools Reference](https://www.w3schools.com/jsref/met_console_assert.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/console/assert)
*   `clear() -> None`: Clears the console. [W3Schools Reference](https://www.w3schools.com/jsref/met_console_clear.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/console/clear)
*   `count(label: str = 'default') -> None`: Logs the number of times that this particular call to count() has been called. [W3Schools Reference](https://www.w3schools.com/jsref/met_console_count.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/console/count)
*   `error(*args) -> None`: Outputs an error message to the console. [W3Schools Reference](https://www.w3schools.com/jsref/met_console_error.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/console/error)
*   `group(*args) -> None`: Creates a new inline group in the console. [W3Schools Reference](https://www.w3schools.com/jsref/met_console_group.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/console/group)
*   `groupCollapsed(*args) -> None`: Creates a new inline group in the console, but collapsed. [W3Schools Reference](https://www.w3schools.com/jsref/met_console_groupcollapsed.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/console/groupCollapsed)
*   `groupEnd() -> None`: Exits the current inline group in the console. [W3Schools Reference](https://www.w3schools.com/jsref/met_console_groupend.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/console/groupEnd)
*   `info(*args) -> None`: Outputs an informational message to the console. [W3Schools Reference](https://www.w3schools.com/jsref/met_console_info.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/console/info)
*   `log(*args) -> None`: Outputs a message to the console. [W3Schools Reference](https://www.w3schools.com/jsref/met_console_log.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/console/log)
*   `table(data) -> None`: Displays tabular data as a table. [W3Schools Reference](https://www.w3schools.com/jsref/met_console_table.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/console/table)
*   `time(label: str = 'default') -> None`: Starts a timer. [W3Schools Reference](https://www.w3schools.com/jsref/met_console_time.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/console/time)
*   `timeEnd(label: str = 'default') -> None`: Stops a timer that was previously started by console.time(). [W3Schools Reference](https://www.w3schools.com/jsref/met_console_timeend.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/console/timeEnd)
*   `trace(*args) -> None`: Outputs a stack trace to the console. [W3Schools Reference](https://www.w3schools.com/jsref/met_console_trace.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/console/trace)
*   `warn(*args) -> None`: Outputs a warning message to the console. [W3Schools Reference](https://www.w3schools.com/jsref/met_console_warn.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/console/warn)

## History

Represents the browser history object for navigation. Available as `ui.htmlwindow.history`. [W3Schools Reference](https://www.w3schools.com/jsref/obj_history.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/History)

### Properties

*   `length -> int`: Returns the number of URLs (pages) in the history list. [W3Schools Reference](https://www.w3schools.com/jsref/prop_his_length.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/History/length)

### Methods

*   `back() -> None`: Loads the previous URL (page) in the history list. [W3Schools Reference](https://www.w3schools.com/jsref/met_his_back.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/History/back)
*   `forward() -> None`: Loads the next URL (page) in the history list. [W3Schools Reference](https://www.w3schools.com/jsref/met_his_forward.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/History/forward)
*   `go(number: int) -> None`: Loads a specific URL (page) from the history list. [W3Schools Reference](https://www.w3schools.com/jsref/met_his_go.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/History/go)

## Location

Represents the browser location object for URL manipulation. Available as `ui.htmlwindow.location`. [W3Schools Reference](https://www.w3schools.com/jsref/obj_location.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Location)

### Properties

*   `hash -> str`: Sets or returns the anchor part (#) of a URL. [W3Schools Reference](https://www.w3schools.com/jsref/prop_loc_hash.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Location/hash)
*   `host -> str`: Sets or returns the hostname and port number of a URL. [W3Schools Reference](https://www.w3schools.com/jsref/prop_loc_host.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Location/host)
*   `hostname -> str`: Sets or returns the hostname of a URL. [W3Schools Reference](https://www.w3schools.com/jsref/prop_loc_hostname.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Location/hostname)
*   `href -> str`: Sets or returns the entire URL. [W3Schools Reference](https://www.w3schools.com/jsref/prop_loc_href.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Location/href)
*   `origin -> str`: Returns the protocol, hostname and port number of a URL. [W3Schools Reference](https://www.w3schools.com/jsref/prop_loc_origin.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Location/origin)
*   `pathname -> str`: Sets or returns the path name of a URL. [W3Schools Reference](https://www.w3schools.com/jsref/prop_loc_pathname.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Location/pathname)
*   `port -> str`: Sets or returns the port number of a URL. [W3Schools Reference](https://www.w3schools.com/jsref/prop_loc_port.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Location/port)
*   `protocol -> str`: Sets or returns the protocol of a URL. [W3Schools Reference](https://www.w3schools.com/jsref/prop_loc_protocol.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Location/protocol)
*   `search -> str`: Sets or returns the querystring part of a URL. [W3Schools Reference](https://www.w3schools.com/jsref/prop_loc_search.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Location/search)

### Methods

*   `assign(url: str) -> None`: Loads a new document. [W3Schools Reference](https://www.w3schools.com/jsref/met_loc_assign.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Location/assign)
*   `reload(force_reload: bool = False) -> None`: Reloads the current document. [W3Schools Reference](https://www.w3schools.com/jsref/met_loc_reload.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Location/reload)
*   `replace(url: str) -> None`: Replaces the current document with a new one. [W3Schools Reference](https://www.w3schools.com/jsref/met_loc_replace.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Location/replace)

## Navigator

Represents the browser navigator object for browser information. Available as `ui.htmlwindow.navigator`. [W3Schools Reference](https://www.w3schools.com/jsref/obj_navigator.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Navigator)

### Properties

*   `appCodeName -> str`: Returns the application code name of the browser. [W3Schools Reference](https://www.w3schools.com/jsref/prop_nav_appcodename.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Navigator/appCodeName)
*   `appName -> str`: Returns the application name of the browser. [W3Schools Reference](https://www.w3schools.com/jsref/prop_nav_appname.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Navigator/appName)
*   `appVersion -> str`: Returns the version information of the browser. [W3Schools Reference](https://www.w3schools.com/jsref/prop_nav_appversion.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Navigator/appVersion)
*   `cookieEnabled -> bool`: Returns true if browser cookies are enabled. [W3Schools Reference](https://www.w3schools.com/jsref/prop_nav_cookieenabled.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Navigator/cookieEnabled)
*   `geolocation`: Returns a geolocation object for the user's location. [W3Schools Reference](https://www.w3schools.com/jsref/prop_nav_geolocation.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Navigator/geolocation)
*   `language -> str`: Returns browser language. [W3Schools Reference](https://www.w3schools.com/jsref/prop_nav_language.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Navigator/language)
*   `onLine -> bool`: Returns true if the browser is online. [W3Schools Reference](https://www.w3schools.com/jsref/prop_nav_online.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Navigator/onLine)
*   `platform -> str`: Returns the platform of the browser. [W3Schools Reference](https://www.w3schools.com/jsref/prop_nav_platform.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Navigator/platform)
*   `product -> str`: Returns the product name of the browser. [W3Schools Reference](https://www.w3schools.com/jsref/prop_nav_product.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Navigator/product)
*   `userAgent -> str`: Returns browser user-agent header. [W3Schools Reference](https://www.w3schools.com/jsref/prop_nav_useragent.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Navigator/userAgent)

### Methods

*   `javaEnabled() -> bool`: Returns whether Java is enabled in the browser. [W3Schools Reference](https://www.w3schools.com/jsref/met_nav_javaenabled.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Navigator/javaEnabled)

## Screen

Represents the browser screen object for screen information. Available as `ui.htmlwindow.screen`. [W3Schools Reference](https://www.w3schools.com/jsref/obj_screen.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Screen)

### Properties

*   `availHeight -> int`: Returns the height of the screen (excluding the Windows Taskbar). [W3Schools Reference](https://www.w3schools.com/jsref/prop_screen_availheight.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Screen/availHeight)
*   `availWidth -> int`: Returns the width of the screen (excluding the Windows Taskbar). [W3Schools Reference](https://www.w3schools.com/jsref/prop_screen_availwidth.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Screen/availWidth)
*   `colorDepth -> int`: Returns the bit depth of the color palette for displaying images. [W3Schools Reference](https://www.w3schools.com/jsref/prop_screen_colordepth.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Screen/colorDepth)
*   `height -> int`: Returns the total height of the screen. [W3Schools Reference](https://www.w3schools.com/jsref/prop_screen_height.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Screen/height)
*   `pixelDepth -> int`: Returns the color resolution (in bits per pixel) of the screen. [W3Schools Reference](https://www.w3schools.com/jsref/prop_screen_pixeldepth.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Screen/pixelDepth)
*   `width -> int`: Returns the total width of the screen. [W3Schools Reference](https://www.w3schools.com/jsref/prop_screen_width.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Screen/width)
