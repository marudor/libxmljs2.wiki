# Namespaces
Namespaces support is provided through the use of
* `namespace()`
* `namespaces()`
* `element.defineNamespace()`

## Constructor
A namespace object cannot be directly created through a constructor, but instead it is created through the element object, with `element.defineNamespace(href, prefix)` or through `element.namespace(href)` or `element.namespace(href, prefix)`. See [[Element]] for details.

## Methods
### namespace.prefix()
> **returns** The prefix of the namespace.  
> Example: For the following node: `<book:novel>A space odysee</book:novel>`  
> `element.namespace().prefix()` would return `'book'`

### namespace.href()
> **returns** The URI of the namespace.  
> Example: For the following node: `<nodel xmlns:book="http://www.example.org/books></novel>`  
> `element.namespace().href()` would return `'http://www.example.org/books'`

## XPath with Namespaces
To retrieve elements which have namespaces attached with an xpath query an object defining the namespace must be passed to the `document.get()` function:  
> `document.get('book:novel', { book: 'http://www.example.org/books'})`