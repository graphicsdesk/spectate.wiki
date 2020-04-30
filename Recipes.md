## Svelte

First we need to install the dependencies for Svelte.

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

