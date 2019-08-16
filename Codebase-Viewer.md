# Component - Codebase Viewer

Allows authorized users to view the codebase associated with a selected project.

## Dependencies
Additional Libraries: [JSZip,](https://stuk.github.io/jszip/) [ ngx-highlightjs,](https://www.npmjs.com/package/ngx-highlightjs) [ highlightjs,](https://www.npmjs.com/package/highlightjs)[ highlight.js](https://www.npmjs.com/package/highlight.js)

All three should be added to the package.json file, but can be installed separately if necessary.

* `npm i jszip`
* `npm i ngx-highlightjs`
* `npm i highlightjs`
* `npm i highlight.js`

Code is downloaded as .zip files retrieved from AWS S3 Buckets. The URLs for these .zip files are stored in the project database and downloaded on page load.

### [JSZip](https://stuk.github.io/jszip/)

JavaScript library for programmatically opening, building, and managing .zip files.
See the website for a discussion of the API and usage examples.

This technology is leveraged in breaking apart the downloaded .zip file for display and selection

### [ngx-highlightjs](https://www.npmjs.com/package/ngx-highlightjs)

Library for highlighting code files.  Provides automatic detection of languages and language appropriate highlighting. Also provides the ability to display code using provided themes.

To configure, import the desired language in app.modules.ts. 

For example: 

`import typescript from 'highlight.js/lib/languages/typescript';`

Then add the imported language to the object returned from the `hljsLanguages` function.

To change the selected theme, alter the line: 

`@import '~highlight.js/styles/github.css';`

For available languages and themes see the 
[documentation](https://highlightjs.readthedocs.io/en/latest/api.html) page

This technology is used in the codeview window to formatting and displaying code.

### [highlightjs](https://www.npmjs.com/package/highlightjs)
### [highlight.js](https://www.npmjs.com/package/highlight.js)

*Dependencies of ngx-highlight.js

## Languages

Included languages are listed in `app-module.ts`, as stated above.  Additionally, the file extension must be added to the array of `goodTypes` in `codebase.component.ts` to prevent the filetype to be filtered during directory structure scanning.

## Known Issues

For some reason, during the process of downloading and preparing a .zip file, the JavaScript `localStorage` object is alterted. This results in the removal of the user, projects, and jwt elements. To prevent/fix this, the current solution is to save the elements of `localStorage` before calling starting the process and then restoring them after. 

## Future Work

Future work on the codebase viewer could include making the viewer work for multiple .zip files on a single project.
Currently, the project object includes an array of projectURLs, of which only first is downloaded and displayed.
For a meta-repo or other multiple .zip project, this solution would be inadequate.