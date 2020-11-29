(This page assumes you are comfortable with [HTML and CSS](https://docs.google.com/document/d/1qC8zC7lfk4TyNe2XIGwAVOa-oVDxmbnvwOGkqkguaZA/edit#heading=h.3gi99aop4c9n).)

The main driver of a Spectate web page is the `src/index.html` file. It uses data from an external source to create a web page. One of the most important pieces of external data is the `body` variable. `body` is an array of elements (a paragraph, an image, and a header are all examples of an "element"). Spectate looks at each element, and depending on the type of the element (paragraph, image, etc.), adds the appropriate HTML to the page. For instance, if Spectate sees a paragraph element, it will simply stack this HTML snippet onto the page:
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

Each element of the `body` array is an object with two keys: `type` and `value`. The value of `type` describes the kind of element we are trying to add (e.g. paragraph, image, graphic). The value of `value` is the actual data associated with that element (e.g. words, image URL, custom HTML).

To define the `body` array, we could write it in JavaScript as an array of objects. But to make our lives easier, and to more smoothly work with words reporters, Spectate uses a Google Doc that is written in a special syntax that can be automatically parsed into an array of `type`-`value` objects. This special syntax is a markup language called ArchieML. Please read through the [ArchieML introduction](http://archieml.org/) up to and including the "freeform arrays" section.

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
…would become this data:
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

As seen in the [Spectate Template Doc](https://docs.google.com/document/d/1JV2fVhKWMo1MHIJqL3oq10mRSOrWPO_iRnRkmD92N5g/edit), we customarily also define variables such as `headline`, `byline`, and `date`. The resulting JSON data becomes:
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
<div class="story">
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
</div>
```

It [loops](https://github.com/posthtml/posthtml-expressions#loops) through the `body` variable. Each element of the `body` array is called `item`. We then use a [switch statement](https://github.com/posthtml/posthtml-expressions#switch-statement) on the `type` property of every `item` in `body` to include the appropriate HTML.

You'll notice that if an element of the `body` array has type "graphic". Recall that the value of a graphic element is an object with one field, "asset", which is the name of your custom HTML file. You can't just include a file with `{{ item.value.asset }}` as the value, because of some peculiarities the order in which PostHTML transforms all this into normal HTML. Thus, you have to manually enter the filename of each HTML file.