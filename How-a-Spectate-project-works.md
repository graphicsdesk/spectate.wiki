At its core, Spectate is a utility that copies template files into a directory. When you create a Spectate project with `spectate create`, you copy a number of directories of files into your current directory.

The most important directory in a Spectate project is `src/`. It contains all your HTML, CSS, and JavaScript.

## `src/index.html` and Google Docs

(This section assumes you are comfortable with [HTML](https://docs.google.com/document/d/1qC8zC7lfk4TyNe2XIGwAVOa-oVDxmbnvwOGkqkguaZA/edit#heading=h.3gi99aop4c9n).)

The main driver of a Spectate web page is the `src/index.html` file. It uses data from an external source to create a web page. We reporters provide that data (we'll get to the how later). The most important piece of data used to create a web page is an array of elements called `body`. (An "element" could be a paragraph, image, graphic, etc.) This array governs the placement of every paragraph, image, graphic, and subheader on the web page. Spectate loops through the array, and for each element adds the appropriate HTML to the web page. For instance, if Spectate sees a paragraph element, it will simply stack this HTML snippet onto the page:
```html
<p class="paragraph">{ element data }</p>
```

If Spectate sees an image element, it will add this HTML:
```html
<img src="{ element data }"/>
```

In Spectate, "graphics" are just custom snippets of HTML. If Spectate sees a graphic element, it will add this HTML:
```html
{ element data }
```

We have to manually tell Spectate what the type of each element is. That's why each element is actually not a string, but an object with two keys: `type` and `value`. The value of `type` describes the kind of element we are trying to add (e.g. paragraph, image, graphic). The value of `value` is the actual data associated with that element (e.g. words, image URL, custom HTML).

To define the `body` array, Spectate uses a Google Doc that is written in a special syntax that can be automatically parsed into an array of `type`-`value` objects. This special syntax is a markup language called ArchieML. Please read through the [ArchieML introduction](http://archieml.org/) up to and including the "freeform arrays" section.

So what we want is `body` to be a freeform array. A Google Doc with this content…
```
[+body]

Leadin. Something to draw the reader in. Graphics is the only visuals and words desk at the Spectator.

Nutgraf. What is the meat of the story? Why does this matter?

{.graphic}
  asset: cool-map.html
{}

[]
```
…would be converted into this data:
```json
{
  "body": [
    {
      "type": "text",
      "value": "Leadin. Something to draw the reader in. Graphics is the only visuals and words desk at the Spectator."
    },
    {
      "type": "text",
      "value": "Nutgraf. What is the meat of the story? Why does this matter?"
    },
    {
      "type": "graphic",
      "value": {
        "asset": "cool-map.html"
      }
    }
  ]
}
```

As seen in the [Spectate Template Doc](https://docs.google.com/document/d/1JV2fVhKWMo1MHIJqL3oq10mRSOrWPO_iRnRkmD92N5g/edit), we customarily also define variables such as `headline`, `byline`, and `date`. The resulting data becomes:
```json
{
  "headline": "The U.S. and Ivy League schools were late to respond to COVID-19.",
  "date": "October 17, 2019",
  "byline": "By <a href=\"https://www.columbiaspectator.com/contributors/Charlotte-Li\">Charlotte Li</a>\nEdited by <a href=\"https://www.columbiaspectator.com/contributors/Jun-Yi-Zhang\">Jun Yi Zhang</a>",
  "top": [],
  "body": [ ... ]
}
```

The `spectate download` command downloads and parses your Google Doc, exposing all the top-level keys as variables that are available in `src/index.html`. Take a look at the midsection of `src/index.html`:

```html
<each loop="item in body">
  <switch expression="item.type">
    <case n="'text'">
      <include src="partials/paragraph.html"></include>
    </case>
    <case n="'subhed'">
      <include src="partials/subhed.html"></include>
    </case>
    <case n="'image'">
      <include src="partials/image.html"></include>
    </case>
    <case n="'graphic'">
      <div class="graphic">
        <if condition="item.value.asset === 'graphic-name.html'">
          <include src="graphic-name.html"></include>
        </if>
      </div>
    </case>
  </switch>
</each>
```

It [loops](https://github.com/posthtml/posthtml-expressions#loops) through the `body` variable. Each element of the `body` array is called `item`. We use a [switch statement](https://github.com/posthtml/posthtml-expressions#switch-statement) on the `type` property of every `item` in `body` to include the HTML snippet that corresponds to each type of element. Note that this is not real HTML. HTML does not have for loops or any advanced logic. This is [PostHTML](https://github.com/posthtml/posthtml): an extension of HTML that allows more expressibility.

Note that the value of a graphic element needs to be an object with one field, "asset", which is the name of your custom HTML file. Also note that if an element of the `body` array has type "graphic", we can't just include a file with `{{ item.value.asset }}` as the value. This is due to some peculiarities about the order in which PostHTML transforms all this into normal HTML. Thus, you have to manually enter the filename of each HTML file.

## Styling and scripting

(This section assumes you are comfortable with [CSS and JavaScript](https://docs.google.com/document/d/1qC8zC7lfk4TyNe2XIGwAVOa-oVDxmbnvwOGkqkguaZA/edit#heading=h.3gi99aop4c9n).)

Notice in the `src/index.html` that there is a link to one stylesheet:
```html
<link rel="stylesheet" href="./styles.scss" />
```

Put all your CSS (or [SCSS](https://sass-lang.com/) if you want) into `src/styles.scss`. `style.scss` can reference/import other styling files from the `src/styles/` directory. It's highly recommended that you make a separate styling file for each major chunk of your project (e.g. two big graphics that don't share the same form and styling).

Notice this other line:
```html
<script src="./script.js"></script>
```

All the JavaScript goes into `src/script.js`. `script.js` can also reference other JavaScript files. Again, it's recommended that you make separate files for each major feature of your project, and that you organize all these files into `src/scripts/`. Don't forget to import it in the main `script.js` file by adding `import './scripts/file-name.js` somewhere at the top of `script.js`.