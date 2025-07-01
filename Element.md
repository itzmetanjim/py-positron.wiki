# Element Class

The Element class represents a single DOM element in the HTML document. Elements are returned by document query methods like `getElementById()`, `querySelector()`, and created by `createElement()`. This class provides comprehensive access to all element properties and methods available in the DOM.

## Overview

The Element class is the foundation of DOM manipulation in PyPositron. Every HTML element becomes an Element object that you can:

- Read and modify properties (text, attributes, styling)
- Handle events (clicks, form input, etc.)
- Navigate the DOM tree (parents, children, siblings)
- Manipulate the element's position and appearance

## Properties

### Basic Element Information

*   `id -> str`: Sets or returns the value of the id attribute of an element. [W3Schools Reference](https://www.w3schools.com/jsref/prop_html_id.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/id)
*   `tagName -> str`: Returns the tag name of an element (e.g., "DIV", "P", "BUTTON"). [W3Schools Reference](https://www.w3schools.com/jsref/prop_element_tagname.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/tagName)
*   `className -> str`: Sets or returns the value of the class attribute of an element. [W3Schools Reference](https://www.w3schools.com/jsref/prop_html_classname.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/className)
*   `classList`: Returns the class name(s) of an element as a DOMTokenList. [W3Schools Reference](https://www.w3schools.com/jsref/prop_element_classlist.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/classList)
*   `attributes`: Returns a NamedNodeMap of an element's attributes. [W3Schools Reference](https://www.w3schools.com/jsref/prop_node_attributes.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/attributes)

### Content Properties

*   `innerText -> str`: Gets or sets the inner text of the element (text content only, no HTML). [W3Schools Reference](https://www.w3schools.com/jsref/prop_node_innertext.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/innerText)
*   `innerHTML -> str`: Gets or sets the inner HTML of the element. **Warning:** This can lead to XSS vulnerabilities if not sanitized properly. [W3Schools Reference](https://www.w3schools.com/jsref/prop_html_innerhtml.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/innerHTML)
*   `textContent -> str`: Sets or returns the textual content of a node and its descendants (similar to innerText but with some differences). [W3Schools Reference](https://www.w3schools.com/jsref/prop_node_textcontent.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent)
*   `outerHTML -> str`: Sets or returns the content of an element (including the start tag and the end tag). [W3Schools Reference](https://www.w3schools.com/jsref/prop_html_outerhtml.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/outerHTML)
*   `outerText -> str`: Sets or returns the outer text content of a node and its descendants. [W3Schools Reference](https://www.w3schools.com/jsref/prop_html_outertext.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/outerText)
*   `value`: Gets or sets the value of a form element (input, textarea, select, etc.). [W3Schools Reference](https://www.w3schools.com/jsref/prop_text_value.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/HTMLInputElement/value)

### Accessibility and User Interaction

*   `accessKey -> str`: Sets or returns the accesskey attribute of an element. [W3Schools Reference](https://www.w3schools.com/jsref/prop_html_accesskey.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/accessKey)
*   `contentEditable -> str`: Sets or returns whether the content of an element is editable or not. [W3Schools Reference](https://www.w3schools.com/jsref/prop_html_contenteditable.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/contentEditable)
*   `isContentEditable -> bool`: Returns true if an element's content is editable. [W3Schools Reference](https://www.w3schools.com/jsref/prop_html_iscontenteditable.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/isContentEditable)
*   `tabIndex -> int`: Sets or returns the value of the tabindex attribute of an element. [W3Schools Reference](https://www.w3schools.com/jsref/prop_html_tabindex.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/HTMLOrForeignElement/tabIndex)
*   `title -> str`: Sets or returns the value of the title attribute of an element (tooltip text). [W3Schools Reference](https://www.w3schools.com/jsref/prop_html_title.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/title)
*   `dir -> str`: Sets or returns the value of the dir attribute of an element (text direction). [W3Schools Reference](https://www.w3schools.com/jsref/prop_html_dir.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/dir)
*   `lang -> str`: Sets or returns the value of the lang attribute of an element. [W3Schools Reference](https://www.w3schools.com/jsref/prop_html_lang.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/lang)

### Dimensions and Position

*   `clientHeight -> int`: Returns the height of an element, including padding but excluding border, scrollbar, and margin. [W3Schools Reference](https://www.w3schools.com/jsref/prop_element_clientheight.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/clientHeight)
*   `clientWidth -> int`: Returns the width of an element, including padding but excluding border, scrollbar, and margin. [W3Schools Reference](https://www.w3schools.com/jsref/prop_element_clientwidth.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/clientWidth)
*   `clientLeft -> int`: Returns the width of the left border of an element. [W3Schools Reference](https://www.w3schools.com/jsref/prop_element_clientleft.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/clientLeft)
*   `clientTop -> int`: Returns the width of the top border of an element. [W3Schools Reference](https://www.w3schools.com/jsref/prop_element_clienttop.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/clientTop)
*   `offsetHeight -> int`: Returns the height of an element, including padding, border and scrollbar. [W3Schools Reference](https://www.w3schools.com/jsref/prop_element_offsetheight.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/offsetHeight)
*   `offsetWidth -> int`: Returns the width of an element, including padding, border and scrollbar. [W3Schools Reference](https://www.w3schools.com/jsref/prop_element_offsetwidth.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/offsetWidth)
*   `offsetLeft -> int`: Returns the horizontal offset position of an element relative to its offset parent. [W3Schools Reference](https://www.w3schools.com/jsref/prop_element_offsetleft.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/offsetLeft)
*   `offsetTop -> int`: Returns the vertical offset position of an element relative to its offset parent. [W3Schools Reference](https://www.w3schools.com/jsref/prop_element_offsettop.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/offsetTop)
*   `offsetParent`: Returns the offset container of an element. [W3Schools Reference](https://www.w3schools.com/jsref/prop_element_offsetparent.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/offsetParent)

### Scroll Properties

*   `scrollHeight -> int`: Returns the entire height of an element, including padding. [W3Schools Reference](https://www.w3schools.com/jsref/prop_element_scrollheight.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/scrollHeight)
*   `scrollWidth -> int`: Returns the entire width of an element, including padding. [W3Schools Reference](https://www.w3schools.com/jsref/prop_element_scrollwidth.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/scrollWidth)
*   `scrollLeft -> int`: Sets or returns the number of pixels an element's content is scrolled horizontally. [W3Schools Reference](https://www.w3schools.com/jsref/prop_element_scrollleft.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/scrollLeft)
*   `scrollTop -> int`: Sets or returns the number of pixels an element's content is scrolled vertically. [W3Schools Reference](https://www.w3schools.com/jsref/prop_element_scrolltop.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/scrollTop)

### DOM Tree Navigation

*   `parentNode`: Returns the parent node of an element. [W3Schools Reference](https://www.w3schools.com/jsref/prop_node_parentnode.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Node/parentNode)
*   `parentElement`: Returns the parent element node of an element. [W3Schools Reference](https://www.w3schools.com/jsref/prop_node_parentelement.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Node/parentElement)
*   `childNodes`: Returns a NodeList of an element's child nodes (includes text nodes). [W3Schools Reference](https://www.w3schools.com/jsref/prop_node_childnodes.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Node/childNodes)
*   `children`: Returns an HTMLCollection of an element's child elements (elements only, no text nodes). [W3Schools Reference](https://www.w3schools.com/jsref/prop_element_children.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/children)
*   `childElementCount -> int`: Returns an element's number of child elements. [W3Schools Reference](https://www.w3schools.com/jsref/prop_element_childelementcount.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/childElementCount)
*   `firstChild`: Returns the first child node of an element. [W3Schools Reference](https://www.w3schools.com/jsref/prop_node_firstchild.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Node/firstChild)
*   `firstElementChild`: Returns the first child element of an element. [W3Schools Reference](https://www.w3schools.com/jsref/prop_element_firstelementchild.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/firstElementChild)
*   `lastChild`: Returns the last child node of an element. [W3Schools Reference](https://www.w3schools.com/jsref/prop_node_lastchild.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Node/lastChild)
*   `lastElementChild`: Returns the last child element of an element. [W3Schools Reference](https://www.w3schools.com/jsref/prop_element_lastelementchild.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/lastElementChild)
*   `nextSibling`: Returns the next node at the same node tree level. [W3Schools Reference](https://www.w3schools.com/jsref/prop_node_nextsibling.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Node/nextSibling)
*   `nextElementSibling`: Returns the next element at the same node tree level. [W3Schools Reference](https://www.w3schools.com/jsref/prop_element_nextelementsibling.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/nextElementSibling)
*   `previousSibling`: Returns the previous node at the same node tree level. [W3Schools Reference](https://www.w3schools.com/jsref/prop_node_previoussibling.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Node/previousSibling)
*   `previousElementSibling`: Returns the previous element at the same node tree level. [W3Schools Reference](https://www.w3schools.com/jsref/prop_element_previouselementsibling.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/previousElementSibling)

### Node Information

*   `nodeName -> str`: Returns the name of a node (usually the tag name for elements). [W3Schools Reference](https://www.w3schools.com/jsref/prop_node_nodename.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Node/nodeName)
*   `nodeType -> int`: Returns the node type of a node (1 for elements). [W3Schools Reference](https://www.w3schools.com/jsref/prop_node_nodetype.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Node/nodeType)
*   `nodeValue -> str`: Sets or returns the value of a node (null for elements). [W3Schools Reference](https://www.w3schools.com/jsref/prop_node_nodevalue.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Node/nodeValue)
*   `ownerDocument`: Returns the root element (document object) for an element. [W3Schools Reference](https://www.w3schools.com/jsref/prop_node_ownerdocument.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Node/ownerDocument)
*   `namespaceURI -> str`: Returns the namespace URI of an element. [W3Schools Reference](https://www.w3schools.com/jsref/prop_node_namespaceuri.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/namespaceURI)

### Styling

*   `style -> Style`: Gets the style object of the element for CSS manipulation. [W3Schools Reference](https://www.w3schools.com/jsref/prop_html_style.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/style)

## Methods

### Event Handling

*   `addEventListener(event_type: str, callback: Callable) -> bool`: Adds an event listener to the element. Returns True if successful. [W3Schools Reference](https://www.w3schools.com/jsref/met_element_addeventlistener.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener)
*   `removeEventListener(event_type: str, callback=None)`: Removes an event handler that has been attached with the addEventListener() method. [W3Schools Reference](https://www.w3schools.com/jsref/met_element_removeeventlistener.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/removeEventListener)

### Focus and Interaction

*   `focus()`: Gives focus to an element. [W3Schools Reference](https://www.w3schools.com/jsref/met_html_focus.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/focus)
*   `blur()`: Removes focus from an element. [W3Schools Reference](https://www.w3schools.com/jsref/met_html_blur.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/blur)
*   `click()`: Simulates a mouse-click on an element. [W3Schools Reference](https://www.w3schools.com/jsref/met_html_click.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/click)

### Attribute Manipulation

*   `getAttribute(name: str) -> str`: Returns the value of an element's attribute. [W3Schools Reference](https://www.w3schools.com/jsref/met_element_getattribute.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/getAttribute)
*   `setAttribute(attr_name: str, value: str)`: Sets an attribute on the element. [W3Schools Reference](https://www.w3schools.com/jsref/met_element_setattribute.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/setAttribute)
*   `removeAttribute(name: str)`: Removes an attribute from an element. [W3Schools Reference](https://www.w3schools.com/jsref/met_element_removeattribute.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/removeAttribute)
*   `hasAttribute(name: str) -> bool`: Returns true if an element has a given attribute. [W3Schools Reference](https://www.w3schools.com/jsref/met_element_hasattribute.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/hasAttribute)
*   `hasAttributes() -> bool`: Returns true if an element has any attributes. [W3Schools Reference](https://www.w3schools.com/jsref/met_node_hasattributes.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/hasAttributes)
*   `getAttributeNode(name: str)`: Returns an attribute node. [W3Schools Reference](https://www.w3schools.com/jsref/met_element_getattributenode.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/getAttributeNode)
*   `setAttributeNode(attr_node)`: Sets or changes an attribute node. [W3Schools Reference](https://www.w3schools.com/jsref/met_element_setattributenode.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/setAttributeNode)
*   `removeAttributeNode(attr_node)`: Removes an attribute node, and returns the removed node. [W3Schools Reference](https://www.w3schools.com/jsref/met_element_removeattributenode.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/removeAttributeNode)

### DOM Tree Manipulation

*   `appendChild(child: Element)`: Appends a child element. Raises TypeError if child is not an Element. [W3Schools Reference](https://www.w3schools.com/jsref/met_node_appendchild.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Node/appendChild)
*   `removeChild(child: Element)`: Removes a child element. Raises TypeError if child is not an Element. [W3Schools Reference](https://www.w3schools.com/jsref/met_node_removechild.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Node/removeChild)
*   `replaceChild(new_child: Element, old_child: Element)`: Replaces a child element. Raises TypeError if arguments are not Elements. [W3Schools Reference](https://www.w3schools.com/jsref/met_node_replacechild.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Node/replaceChild)
*   `insertBefore(new_node: Element, reference_node: Element) -> Element`: Inserts a new child node before an existing child node. [W3Schools Reference](https://www.w3schools.com/jsref/met_node_insertbefore.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Node/insertBefore)
*   `cloneNode(deep: bool = False) -> Element`: Clones an element. If deep is True, clones all descendants. [W3Schools Reference](https://www.w3schools.com/jsref/met_node_clonenode.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Node/cloneNode)
*   `remove()`: Removes an element from the DOM. [W3Schools Reference](https://www.w3schools.com/jsref/met_element_remove.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/remove)

### Modern DOM Manipulation

*   `append(*nodes)`: Adds (appends) one or several nodes (element) or strings after the last child of an element. [W3Schools Reference](https://www.w3schools.com/jsref/met_element_append.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/append)
*   `after(*nodes)`: Inserts one or more nodes (elements) or strings after an element. [W3Schools Reference](https://www.w3schools.com/jsref/met_element_after.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/after)
*   `before(*nodes)`: Inserts one or more nodes (elements) or strings before an element. [W3Schools Reference](https://www.w3schools.com/jsref/met_element_before.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/before)
*   `insertAdjacentElement(position: str, element: Element) -> Element`: Inserts a new HTML element at a position relative to an element. Position values: "beforebegin", "afterbegin", "beforeend", "afterend". [W3Schools Reference](https://www.w3schools.com/jsref/met_node_insertadjacentelement.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/insertAdjacentElement)
*   `insertAdjacentHTML(position: str, html: str)`: Inserts an HTML formatted text at a position relative to an element. Position values: "beforebegin", "afterbegin", "beforeend", "afterend". [W3Schools Reference](https://www.w3schools.com/jsref/met_node_insertadjacenthtml.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/insertAdjacentHTML)
*   `insertAdjacentText(position: str, text: str)`: Inserts text into a position relative to an element. Position values: "beforebegin", "afterbegin", "beforeend", "afterend". [W3Schools Reference](https://www.w3schools.com/jsref/met_node_insertadjacenttext.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/insertAdjacentText)

### Element Query Methods

*   `querySelector(selector: str) -> Element`: Returns the first child element that matches a CSS selector(s). [W3Schools Reference](https://www.w3schools.com/jsref/met_element_queryselector.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/querySelector)
*   `querySelectorAll(selector: str) -> ElementList`: Returns all child elements that matches a CSS selector(s). [W3Schools Reference](https://www.w3schools.com/jsref/met_element_queryselectorall.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/querySelectorAll)
*   `getElementsByClassName(class_name: str) -> ElementList`: Returns a collection of child elements with a given class name. [W3Schools Reference](https://www.w3schools.com/jsref/met_element_getelementsbyclassname.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/getElementsByClassName)
*   `getElementsByTagName(tag_name: str) -> ElementList`: Returns a collection of child elements with a given tag name. [W3Schools Reference](https://www.w3schools.com/jsref/met_element_getelementsbytagname.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/getElementsByTagName)
*   `closest(selector: str) -> Element`: Searches the DOM tree for the closest element that matches a CSS selector. [W3Schools Reference](https://www.w3schools.com/jsref/met_element_closest.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/closest)
*   `matches(selector: str) -> bool`: Returns true if an element is matched by a given CSS selector. [W3Schools Reference](https://www.w3schools.com/jsref/met_element_matches.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/matches)

### Element Information

*   `getBoundingClientRect()`: Returns the size of an element and its position relative to the viewport. [W3Schools Reference](https://www.w3schools.com/jsref/met_element_getboundingclientrect.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/getBoundingClientRect)
*   `scrollIntoView(align_to_top: bool = True)`: Scrolls the element into the visible area of the browser window. [W3Schools Reference](https://www.w3schools.com/jsref/met_element_scrollintoview.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/scrollIntoView)

### Element Comparison and Testing

*   `contains(other: Element) -> bool`: Returns true if a node is a descendant of a node. [W3Schools Reference](https://www.w3schools.com/jsref/met_node_contains.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Node/contains)
*   `hasChildNodes() -> bool`: Returns true if an element has any child nodes. [W3Schools Reference](https://www.w3schools.com/jsref/met_node_haschildnodes.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Node/hasChildNodes)
*   `compareDocumentPosition(other: Element) -> int`: Compares the document position of two elements. [W3Schools Reference](https://www.w3schools.com/jsref/met_node_comparedocumentposition.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Node/compareDocumentPosition)
*   `isEqualNode(other: Element) -> bool`: Checks if two elements are equal. [W3Schools Reference](https://www.w3schools.com/jsref/met_node_isequalnode.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Node/isEqualNode)
*   `isSameNode(other: Element) -> bool`: Checks if two elements are the same node. [W3Schools Reference](https://www.w3schools.com/jsref/met_node_issamenode.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Node/isSameNode)

### Utility Methods

*   `normalize()`: Joins adjacent text nodes and removes empty text nodes in an element. [W3Schools Reference](https://www.w3schools.com/jsref/met_node_normalize.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Node/normalize)
*   `toString() -> str`: Converts an element to a string. [W3Schools Reference](https://www.w3schools.com/jsref/jsref_tostring_string.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Element/toString)
*   `isDefaultNamespace(namespace_uri: str) -> bool`: Returns true if a given namespaceURI is the default. [W3Schools Reference](https://www.w3schools.com/jsref/met_node_isdefaultnamespace.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Node/isDefaultNamespace)

## Common Event Types for addEventListener

### Mouse Events
([W3Schools Reference](https://www.w3schools.com/jsref/dom_obj_event.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/Events#mouse_events))

*   `"click"`: Triggered when an element is clicked
*   `"dblclick"`: Triggered when an element is double-clicked
*   `"mousedown"`: Triggered when a mouse button is pressed down
*   `"mouseup"`: Triggered when a mouse button is released
*   `"mouseover"`: Triggered when the mouse pointer moves over an element
*   `"mouseout"`: Triggered when the mouse pointer leaves an element
*   `"mouseenter"`: Triggered when the mouse pointer enters an element
*   `"mouseleave"`: Triggered when the mouse pointer leaves an element
*   `"mousemove"`: Triggered when the mouse pointer moves within an element

### Keyboard Events
([W3Schools Reference](https://www.w3schools.com/jsref/obj_keyboardevent.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/Events#keyboard_events))

*   `"keydown"`: Triggered when a key is pressed down
*   `"keyup"`: Triggered when a key is released
*   `"keypress"`: Triggered when a key is pressed (deprecated, use keydown/keyup instead)

### Form Events
([W3Schools Reference](https://www.w3schools.com/jsref/dom_obj_event.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/Events#form_events))

*   `"change"`: Triggered when the value of a form element changes
*   `"input"`: Triggered when the value of an input element changes
*   `"submit"`: Triggered when a form is submitted
*   `"reset"`: Triggered when a form is reset
*   `"focus"`: Triggered when an element gains focus
*   `"blur"`: Triggered when an element loses focus
*   `"focusin"`: Triggered when an element is about to receive focus
*   `"focusout"`: Triggered when an element is about to lose focus

### Touch Events (for mobile devices)
([W3Schools Reference](https://www.w3schools.com/jsref/obj_touchevent.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/Events#touch_events))

*   `"touchstart"`: Triggered when a touch point is placed on the touch surface
*   `"touchend"`: Triggered when a touch point is removed from the touch surface
*   `"touchmove"`: Triggered when a touch point is moved along the touch surface
*   `"touchcancel"`: Triggered when a touch point has been disrupted

### Drag and Drop Events
([W3Schools Reference](https://www.w3schools.com/html/html5_draganddrop.asp) | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/Events#drag_drop_events))

*   `"drag"`: Triggered when an element is being dragged
*   `"dragstart"`: Triggered when drag operation starts
*   `"dragend"`: Triggered when drag operation ends
*   `"dragover"`: Triggered when dragged element is over a drop target
*   `"dragenter"`: Triggered when dragged element enters a drop target
*   `"dragleave"`: Triggered when dragged element leaves a drop target
*   `"drop"`: Triggered when dragged element is dropped

## Usage Examples

### Basic Element Manipulation

```python
def main(ui):
    # Get an element
    button = ui.document.getElementById("myButton")
    
    # Modify content
    button.innerText = "Click Me!"
    button.setAttribute("disabled", "false")
    
    # Styling
    button.style.backgroundColor = "blue"
    button.style.color = "white"
    button.style.padding = "10px 20px"
    
    # Add event handler
    def handle_click():
        button.innerText = "Clicked!"
        button.style.backgroundColor = "green"
    
    button.addEventListener("click", handle_click)
```

### Form Handling

```python
def main(ui):
    # Get form elements
    name_input = ui.document.getElementById("nameInput")
    email_input = ui.document.getElementById("emailInput")
    submit_btn = ui.document.getElementById("submitBtn")
    
    def validate_form():
        name = name_input.value.strip()
        email = email_input.value.strip()
        
        # Enable/disable submit button based on validation
        if name and "@" in email:
            submit_btn.removeAttribute("disabled")
            submit_btn.style.opacity = "1"
        else:
            submit_btn.setAttribute("disabled", "true")
            submit_btn.style.opacity = "0.5"
    
    # Add input event listeners for real-time validation
    name_input.addEventListener("input", validate_form)
    email_input.addEventListener("input", validate_form)
    
    # Initial validation
    validate_form()
```

### Dynamic Content Creation

```python
def main(ui):
    container = ui.document.getElementById("container")
    
    def add_item(text):
        # Create new elements
        item = ui.document.createElement("div")
        item.className = "list-item"
        item.innerText = text
        
        # Add remove button
        remove_btn = ui.document.createElement("button")
        remove_btn.innerText = "Remove"
        remove_btn.style.marginLeft = "10px"
        
        def remove_item():
            item.remove()
        
        remove_btn.addEventListener("click", remove_item)
        
        # Assemble and add to container
        item.appendChild(remove_btn)
        container.appendChild(item)
    
    # Add some initial items
    add_item("First item")
    add_item("Second item")
    add_item("Third item")
```

### DOM Tree Navigation

```python
def main(ui):
    def highlight_siblings(element):
        # Get parent and iterate through siblings
        parent = element.parentElement
        if parent:
            children = parent.children
            for i in range(len(children)):
                child = children[i]
                if child != element:
                    child.style.backgroundColor = "yellow"
                else:
                    child.style.backgroundColor = "lightblue"
    
    # Add click handlers to all buttons
    buttons = ui.document.getElementsByTagName("button")
    for button in buttons:
        button.addEventListener("click", lambda: highlight_siblings(button))
```

### Advanced Event Handling

```python
def main(ui):
    # Multi-event handling
    input_field = ui.document.getElementById("searchInput")
    search_results = ui.document.getElementById("searchResults")
    
    def handle_focus():
        input_field.style.borderColor = "blue"
        input_field.style.boxShadow = "0 0 5px rgba(0,0,255,0.3)"
    
    def handle_blur():
        input_field.style.borderColor = ""
        input_field.style.boxShadow = ""
    
    def handle_input():
        query = input_field.value
        if len(query) > 2:
            # Simulate search results
            search_results.innerHTML = f"<p>Searching for: {query}</p>"
        else:
            search_results.innerHTML = ""
    
    def handle_keydown(event):
        # You can access event information if needed
        if input_field.value == "" and len(input_field.value) == 0:
            search_results.innerHTML = "<p>Start typing to search...</p>"
    
    # Add multiple event listeners
    input_field.addEventListener("focus", handle_focus)
    input_field.addEventListener("blur", handle_blur)
    input_field.addEventListener("input", handle_input)
    input_field.addEventListener("keydown", handle_keydown)
```

## Best Practices

1. **Cache element references**: Store frequently accessed elements in variables rather than selecting them repeatedly.

2. **Use specific selectors**: When possible, use `getElementById()` as it's the fastest selection method.

3. **Check element existence**: Always verify that elements exist before manipulating them.

4. **Use appropriate content properties**: 
   - Use `innerText` for plain text content
   - Use `innerHTML` only when you need to insert HTML (and ensure it's safe)
   - Use `textContent` for cross-browser compatibility

5. **Handle events efficiently**: Remove event listeners when they're no longer needed to prevent memory leaks.

6. **Use modern DOM methods**: Prefer `append()`, `before()`, `after()` over older methods when possible.

7. **Validate form inputs**: Always validate user input both in real-time and before submission.

## Related Classes

- **[Document](Document)**: The document object that contains elements
- **[ElementList](ElementList)**: Collections of elements returned by query methods
- **[Style](Style)**: CSS styling interface for elements
- **[HTMLWindow](HTMLWindow)**: Browser window functionality
