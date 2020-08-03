# Document

The Document class represents an XML document. It can be created by
instantiating an object using the "new" keyword or by parsing a document.

## Constructor

### new libxmljs.Document(version, encoding);

>Instantiate a new document setting the version to version and the encoding
to encoding.

>**args**  
*version* - a string representing the desired document version (default '1.0')
*encoding* - a string representing the desired document encoding (default 'utf8') 


>**returns**  a new document object

## Properties

### doc.errors

>An array of recoverable errors encountered while parsing the document

>**returns**  an array of [`Error` objects](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error
) with the following additional properties: `domain, code, level, column, line`. See [SyntaxError](https://github.com/libxmljs/libxmljs/wiki/SyntaxError) for more information on them.
>
> As the objects are instances of `Error`, you can access standard properties such as `name` and `message` on them as well, e.g.:
>
> ```
> doc.validationErrors[0].message // Element 'comment': Character content other than whitespace is not allowed because the content type is 'element-only'.
> doc.validationErrors[0].domain // 17
> doc.validationErrors[0].code // 1843
> // ...
> ```

### doc.validationErrors

>An array of validation errors occurred during the last call to `doc.validate`

>**returns**  an array of **TODO** Errors, see the bottom of https://github.com/libxmljs/libxmljs/wiki.

## Methods


### doc.child(idx)

>A convenience method to get the idxth child of the root element
See Element#child for more information

>**args**  
*idx* - a zero indexed integer representing the child element to return  


>**returns**  a element object or null

### doc.childNodes()

>Get all the children of the root node

>**returns**  an array of element objects

### doc.encoding()

>Gets the document's encoding

>**returns**  a string representation of the document encoding

### doc.encoding(enc)

>Sets the document's encoding

>**args**  
*enc* - must be a string representing the desired encoding  


>**returns**  the document object

### doc.validate(xsdDoc)

>Validates a document against an XSD document.

>**args**
*xsdDoc* - a Document instance (of an XSD document in most cases) to validate against


>**returns**  True on validation success, false otherwise. In any case, `doc.validationErrors` is filled with the errors, if any.

### doc.find(xpath)

>A convenience method to search the document starting at the root node
See Element#find for more information

>**args**  
*xpath* - must be a string representing the xpath to search  


>**returns**  an array of element objects

### doc.get(xpath)

>A convenience method to search the document and get the first node in the
results
See Element#get for more information

>**returns**  a element object or null

### doc.get(xpath, ns_uri)

>A convenience method to search the document and get the first node in the
results. This overload takes a namespace URI.
See Element#get for more information

>**returns**  a element object or null


### doc.node(name, content)

>A convenience method for creating and setting the root node

>**args**
*name* - the tag name
*content* - text content of the node (a string)

>**returns** the newly created node

### doc.root()

>Get the root element of the document

>**returns**  an element object or null. If the only element contained in the document is a comment node null will be returned.

### doc.root(node)

>Set the root element of the document.

>**returns**  the node object.

### doc.toString([formatting])

>Renders the document to a string

>**args**
*formatting* - an optional boolean to indicate whether the output is formatted (newlines, indentation, etc) or not. Default is `true`. Specify `false` if you wish to have unformatted output.

>**returns**  a string representation of the document

### doc.type()

> Returns the type when considered as a node.

>**returns**  "document" (a string)

### doc.version()

>Gets the document version.

>**returns**  a string representation of the document version

### doc.setDtd(name, ext, sys)

>Sets the Dtd on the document.

>**args**  
*name* - Name of the DTD  
*ext* - The external id for the DTD  
*sys* - The system id for the DTD  

### doc.getDtd()

>Get the Dtd of the document.

>**returns**  the dtd object.