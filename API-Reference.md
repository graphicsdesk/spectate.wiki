```
usage: spectate <command>

These are common Spectate commands:
  create        Create a Spectate project
  init          Set remote links for a newly created project
  clone         Clone an existing Spectate project
  download      Download the Google Doc
  build         Clear the contents of dist/ and npm run build
  publish       Build and upload assets
  gh-publish    Publish and push to a gh-pages branch
  config-docs   Reset Google Docs authentication
  update        Update Spectate itself
```

### `spectate download`

Runs `/process/download-doc.js`, which lives in your project, with keys stored in the Spectate directory. The script downloads the Google Doc and processes its contents with ArchieML.

**ArchieML:** The ArchieML output is prettified and written to `/data/doc.json`. Sometimes you may want to import variables stored in the Google Doc to the script, but this may be a bad idea if your doc is large because it would be put into the JavaScript build. I basically just have this file to debug formatting errors from the doc download.

The ArchieML output is also stored in the PostHTML config (`.posthtmlrc`) as the [`locals` object](https://github.com/posthtml/posthtml-expressions#options) for the [Expressions plugin](https://github.com/posthtml/posthtml-expressions). (When changing locals for posthtml-expressions, live reload [seems](https://github.com/parcel-bundler/parcel/issues/2317) to only invalidate the cache of `.posthtmlrc` and not JavaScript configs.)

**PostHTML:** The [Expressions](https://github.com/posthtml/posthtml-expressions) plugin isn't meant to be very smart. Consider this code block, which should only render multiple paragraphs if the [local](https://github.com/posthtml/posthtml-expressions#locals) `text` [exists](https://stackoverflow.com/questions/5113374/javascript-check-if-variable-exists-is-defined-initialized) (which is determined by whether the `text` variable exists in the Google Doc).

```html
<if condition="typeof text !== 'undefined'">
  <each loop="item in text.split('\n')">
    <p>{{ item }}</p>
  </each>
</if>
```

The `expressions` plugin will throw `TypeError: Cannot read property 'split' of undefined`. The `if` block only considers whether some HTML should be included, not whether it should be processed, so `expressions` will still try to split the undefined value.

To conditionally include a variable based on its existence in the Google Doc, you have to go into the `download-doc.js` script and manually add a default value. You can do this by adding a variable to the `DEFAULT_LOCALS` object at the top of the script. This object sets the default values of the [locals object](https://github.com/posthtml/posthtml-expressions#options).

Note that setting the default value of `text` to `null` in the previous example will still lead to the error `TypeError: Cannot read property 'split' of null` for the same reason as above. The default value of a local should be set considering the operations that it must go through (e.g. empty string if splitting, empty array if looping). (This manual setting is the only reason why I haven't yet centralized `/process/download-doc.js`).

```html
<!-- text default was set to '' -->
<if condition="text.length > 0">
  <each loop="item in text.split('\n')">
    <p>{{ item }}</p>
  </each>
</if>
```

You could also account for the operation in an expression itself, but you might risk repeating code.

```html
<!-- text was left undefined -->
<each loop="item in (typeof text === 'undefined' ? [] : text).split('\n')">
  <p>{{ item }}</p>
</each>

<!-- text was left undefined -->
<!-- but we want a container to always exist, so we must repeat some logic -->
<if condition="typeof text !== 'undefined'">
  <div class="paragraphs">
    <each loop="item in (typeof text === 'undefined' ? [] : text).split('\n')">
      <p>{{ item }}</p>
    </each>
  </div>
</if>
```

Keep in mind that this only works for surface-level locals, not nested ones, because I am [shallow cloning](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax) `DEFAULT_LOCALS` with the ArchieML output and the config.