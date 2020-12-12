## Svelte

### Basic

First, we need to install the dependencies for Svelte.

```
npm install -D parcel-plugin-svelte svelte
```

Make a new directory for Svelte components at `/src/components/`. Add a target element to render to in `index.html`, e.g. `<div id="svelte-root"></div>`. Finally, render the root component:

```js
import App from './components/App.svelte';

const app = new App({
  target: document.getElementById('svelte-root'),
});
```

### SCSS

To get SCSS working, we need to configure [Svelte's preprocessing](https://svelte.dev/docs#svelte_preprocess) with [`svelte-preprocess-sass`](https://github.com/ls-age/svelte-preprocess-sass). First, install the necessary dependencies:
```
npm install -D svelte-preprocess-sass node-sass
```

Next, write a [`svelte.config.js`](https://github.com/DeMoorJasper/parcel-plugin-svelte#configuration) file with the following contents:
```js
const { sass } = require('svelte-preprocess-sass');

module.exports = {
  preprocess: {
    style: sass({}, { name: 'scss' }),
  },
};
```

Now all `<style>` elements in your components that have a `type="text/sass"` or `lang="sass"` attribute will be preprocessed by sass.

## ESLint

https://github.com/sveltejs/eslint-plugin-svelte3

## Troubleshooting

See https://github.com/DeMoorJasper/parcel-plugin-svelte/issues/152