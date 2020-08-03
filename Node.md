# Node
The node class is the parent class of **Element**, **Comment**, and **Attribute** objects. It is not possible to instantiate objects of type node directly. Instead the respective subclasses have to be used. Never the less the Node class provides a set of functions that every subclass of Node has.
They are:

### node.doc()

> **returns** The document object to which the node belongs to.

### node.parent()

> **returns** The parent node of this node or null

### node.namespace()

> **returns** The namespace this node belongs to or null. For comment nodes always null.

### node.namespaces([local])

> **returns** An array of namespaces that the object belongs to.

> **args**
*local* - an optional argument. If it is `true`, only the namespace declarations local to this node are returned, rather than all of the namespaces in scope at this node (including the ones from the parent elements).

### node.prevSibling()

> **returns** The previous sibling of this node in the document tree.

### node.nextSibling()

> **returns** The next sibling of this node in the document tree.

### node.line()

> **returns** The number of the line in which this node will end up in the string serialized version of the document to which it belongs.

### node.type()

> **returns** The type of the node, current returns one of ('comment', 'element', 'text', 'attribute', 'dtd', 'cdata' or 'pi')

### node.remove()

> **returns** Removes this element from the document tree

### node.clone()

> **returns** Creates a copy of the node.

### node.toString([options])

> **returns** Serializes the node to a string. The string will contain all contents of the node formatted as XML and can be used to print the node.

> **args**
*options* - an optional argument. If boolean, equivalent to named "format" option, indicating whether the output is formatted (newlines, indentation, etc). Default is false. If an object, supports "declaration" (XML_SAVE_NO_DECL), "format" (XML_SAVE_FORMAT), "selfCloseEmpty" (XML_SAVE_NO_EMPTY), and "whitespace" (XML_SAVE_WSNONSIG) boolean options. Also supports "type" option with value "xml" (XML_SAVE_AS_XML), "html" (XML_SAVE_AS_HTML) or "xhtml" (XML_SAVE_XHTML).