# Attribute
The attribute class represents an XML attribute, e.g. `<foo bar="baz"/>`

## Constructor

The constructor for attributes is not exposed. Attributes should be created directly on [Element](Element) objects using the `attr()` method.

## Methods

### attribute.name()
>Get the name of the attribute

### attribute.value()
>Get the content of the attribute node
>**returns** - the content string

### attribute.value(content)
>Set the content of the attribute node

>**args**
*content* - a string representing the new text content for the attribute node

>**returns** - the Attribute object

### attribute.namespace()
>Get the attribute's namespace

>**returns** - a Namespace object or null

### attribute.remove()
>Removes the attribute
