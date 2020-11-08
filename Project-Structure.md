## `src/`

The most important directory in a Spectate project is `src/`. It contains all your HTML, CSS, and JavaScript. Inside `src/`, the `index.html` file pieces everything together: it uses (and reuses) small chunks of HTML from the `partials/` directory (e.g. `paragraph.html`, `footer.html`); it references your main CSS file (`style.scss`) and your main JavaScript file (`script.js`). 

`style.scss` can reference/import other styling files from the `src/styles/` directory. It's highly recommended that you make a separate styling file for each major chunk of your project (e.g. two big graphics that don't share the same form and styling). 

`script.js` can also reference other JavaScript files. Again, it's recommended that you make separate files for each major feature of your project, and that you organize all these files into `src/scripts/`.

## Illustrator

The `ai/` folder should contain all your Illustrator files. The `ai/ai2html-config.json` is a configuration file that tells ai2html where to output the HTML files and what fonts to use.

## Other

The rest of the folder structure of a Spectate project is explained below (directories are bolded):

| Name | Description |
| ---- | ----------- |
| **data** | Recommended place to store data files |
| **node_modules** | Contains all your npm dependencies |
| **patches** |
| .gitignore | File that tells GitHub to ignore certain files (like **node_modules**) |
| .posthtmlrc | An important file in the Google Docs to `index.html` pipeline. [Explained here](https://github.com/graphicsdesk/spectate/wiki/Google-Docs-and-ArchieML). |
| README.md | Where you should document things |
| package.json | File that contains npm dependencies and build scripts |