# Processing Instruction
The processing instruction class represents an XML processing instruction, e.g. `<?xml-stylesheet type="text/xsl" href="style.xsl"?>`

## Constructor

### new libxml.ProcessingInstruction(doc, name, content)

> Creates a new processing instruction object for a given document. Name will be set as the name of the processing instruction and content will be set as its content.

>**args**
*doc* - a document object to provide context for the processing instruction node
*name* - a string representing the name of the processing instruction
*content* - a string representing the content of the processing instruction

### pi.name()
>Get the name of the processing instruction node

### pi.name(content)
>Set the name of the processing instruction node
>**returns** - the name string

>**args**
*name* - the new name for the processing instruction node

>**returns** - the processing instruction object

### pi.text()
>Get the content of the processing instruction node

### pi.text(content)
>Set the content of the processing instruction node
>**returns** - the content string

>**args**
*content* - the new contents for the processing instruction node

>**returns** - the processing instruction object