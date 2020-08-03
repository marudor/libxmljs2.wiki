# Libxmljs 

The module export object that comes from `require('libxmljs2')`

### Properties


**version**  

>Get the current version of libxml.js

>**returns** a string

**libxml_version**  

>Get the compiled version of libxml

>**returns** a string

**libxml_parser_version**  

>Get the loaded version of libxml

>**returns** a string

### Functions

**parseXmlString(string)**

>Parse the string as xml and return a Document object. Throws if there was an error parsing

>**returns** a Document

**parseHtmlString(string)**

>Parse the string as html and return a Document object. Throws if there was an error parsing

>**returns** a Document

**parseHtmlFragment(string)**

>Parse the string as an html fragment

>**returns** a Document

**memoryUsage()**

>Get the amount of memory allocated by libxml

>**returns** number of bytes

**nodeCount()**

>Get the number of nodes that haven't been freed

>**returns** number of nodes

### Parser options

 - **recover** - recover on errors Relaxed parsing (XML_PARSE_RECOVER: 1)
 - **noent** - substitute entities (XML_PARSE_NOENT: 2)
 - **dtdload** - load the external subset (XML_PARSE_DTDLOAD: 4)
 - **doctype** - include default a doctype if not found (HTML_PARSE_NODEFDTD: 4)
 - **dtdattr** - default DTD attributes (XML_PARSE_DTDATTR: 8)
 - **dtdvalid** - validate with the DTD (XML_PARSE_DTDVALID: 16)
 - **noerror** - suppress error reports, default: false (XML_PARSE_NOERROR: 32)
 - **errors** (alias) - error reports, default: true (XML_PARSE_NOERROR: 32)
 - **nowarning** - suppress warning reports, default: false (XML_PARSE_NOWARNING: 64)
 - **warnings** (alias) - warning reports, default: true (XML_PARSE_NOWARNING: 64)
 - **pedantic** - pedantic error reporting (XML_PARSE_PEDANTIC: 128)
 - **noblanks** - remove blank nodes, default: false (XML_PARSE_NOBLANKS: 256)
 - **blanks** (alias) - blank nodes, default: true (HTML_PARSE_NOBLANKS: 256)
 - **sax1** - use the SAX1 interface internally ( 512) (XML_PARSE_SA: 1)
 - **xinclude** - Implement XInclude substitition (XML_PARSE_XINCLUDE: 1024)
 - **nonet** - Forbid network access, default: false (XML_PARSE_NONET: 2048)
 - **net** - network access, default: true (XML_PARSE_NONET: 2048)
 - **nodict** - Do not reuse the context dictionnary (XML_PARSE_NODICT: 4096)
 - **dict** - Do not reuse the context dictionnary (XML_PARSE_NODICT: 4096)
 - **nsclean** - remove redundant namespaces declarations (XML_PARSE_NSCLEAN: 8192)
 - **implied** - Do not add implied html/body elements (HTML_PARSE_NOIMPLIED: 8192)
 - **nocdata** - merge CDATA as text nodes (XML_PARSE_NOCDATA: 16384)
 - **cdata** - merge CDATA as text nodes (XML_PARSE_NOCDATA: 16384)
 - **noxincnode** - do not generate XINCLUDE START/END nodes, default: false (XML_PARSE_NOXINCNODE: 32768)
 - **xinclude** (alias) - generate XINCLUDE START/END nodes, default: true (XML_PARSE_NOXINCNODE: 32768)
 - **compact** - compact small text nodes; no modification of the tree allowed afterwards (will possibly crash if you try to modify the tree) (XML_PARSE_COMPACT: 65536)
 - **old** - 10", 131072: parse using XML-1.0 before update 5 (XML_PARSE_OL: 10)
 - **nobasefix** - do not fixup XINCLUDE xml:base uris, default: false (XML_PARSE_NOBASEFIX: 262144)
 - **basefix** (alias) - fixup XINCLUDE xml:base uris, default: true (XML_PARSE_NOBASEFIX: 262144)
 - **huge** - relax any hardcoded limit from the parser (XML_PARSE_HUGE: 524288)
 - **oldsax** - parse using SAX2 interface before 2.7.0 (XML_PARSE_OLDSAX: 1048576)
 - **ignore_enc** - ignore internal document encoding hint (XML_PARSE_IGNORE_ENC: 2097152)
 - **big_lines** - Store big lines numbers in text PSVI field (XML_PARSE_BIG_LINES: 4194304)
