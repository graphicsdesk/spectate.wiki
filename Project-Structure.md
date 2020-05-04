The full folder structure of a Spectate project is explained below (directories are bolded):

| Name | Description |
| ---- | ----------- |
| **ai** | Contains all Illustrator files |
| **ai**/ai2html-config.json | File that sets settings for ai2html like output directory and fonts |
| **data** |
| **node_modules** | Contains all your npm dependencies |
| **patches** |
| **src** | Contains all your source code |
| **src/partials** | Partials are small HTML components that get included |
| **src/scripts** | Contains JavaScript code |
| **src/styles** | Contains SCSS code |
| **src**/index.html | Entry point for your app |
| **src**/script.js | Main script where you import/use all your other scripts |
| **src**/styles.scss | Main stylesheet where you write and import styles |
| .gitignore | File that tells GitHub to ignore certain files (like **node_modules**) |
| .posthtmlrc | |
| README.md | |
| package.json | File that contains npm dependencies and build scripts |