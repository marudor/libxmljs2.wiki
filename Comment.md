# Comment
The comment class represents an XML comment, e.g. `<!--some comment-->`

## Constructor

### new libxml.Comment(doc, content)

> Creates a new comment object for a given document. Content will be set as the comments content.

>**args**
*doc* - a document object to provide context for the comment node
*content* - a string representing the content of the comment

### comment.text()
>Get the content of the comment node

### comment.text(content)
>Set the content of the comment node
>**returns** - the content string

>**args**
*content* - the new contents for the comment node

>**returns** - the comment object

## Notes
* To create an empty comment node (e.g `<!---->`) you need to explicitly call `text('')`, simply creating a node like
`libxml.Comment(doc, '')` is not enough.
* If a comment node can be added to a document object like so: `doc.root(comment)`, however calling `doc.root()` on a document object which only contains a single comment element and no other element, will return `null` and not the comment object.