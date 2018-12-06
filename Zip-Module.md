### Module Structure
   **zip.component
   lineNumber.pipe 
   lex.pipe**

***

Zip File Explorer is a module to view zip Github codebases based on links in the project service from core modules.
Additionally Zip File Explorer can open up local zip files of codebases.

lineNumber pipe simply adds lines numbers to a string based on it line breaks. text display:   
    hello \n world | lineNumber   becomes "   1 hello \n   2 world"
LineNumber pipe should be used on text display in pre tags or divs with white-space: pre set, as carriage returns are ignored by default in most html tags

Lex pipe parses text to properly display with highlighting based on token syntax. Lex pipe also converts chevrons into displayable elements for innerhtml setting. the resulting output is a collection of span elements and text nodes. This pipe includes the DomSanitizer to allow the resulting text to be displayed in [innerhtml] dom property. 
