Zip Module facilitates the viewing of Github repositories: allowing users to view project zip links from an s3 buckets. 

### Module Structure
   **zip.component
   lineNumber.pipe 
   lex.pipe**

***

Zip File Explorer is a module to view zip Github codebases based on links in the project service from core modules.
Additionally Zip File Explorer can open up local zip files of codebases.

**zip** is a component to open and render zip files. it uses JSZip to accomplish the unpacking of Zip files (generally passed as blobs). the resulting zip Object is unpacked and converted into plain text using a decoder.

**lineNumber** pipe simply adds lines numbers to a string based on the string's line breaks. text display:   
    hello \n world | lineNumber   becomes "   1 hello \n   2 world"
LineNumber pipe should be used on text display in pre tags or divs with white-space: pre set, as carriage returns are ignored by default in most html tags

**Lex** pipe parses text to properly display with highlighting based on token syntax. Lex pipe also converts chevrons into displayable elements for innerhtml setting without allowing html/script injection. the resulting output is a collection of span elements and text nodes. This pipe includes the DomSanitizer to allow the resulting text to be displayed in [innerhtml] dom property in angular. 
     Lex pipe uses a 'lex' object that uses property binding to associate regular expression with tokens for replacement 
     in text. Javascript replace all with regular expression allow \$& as the replacement matching the original matched 
     object.  string.replace(/=/g,"\$&") would replace all = with itself.

