The content of a Spectate project is driven by a Google Doc. The Doc must be written in a special structured language called ArchieML. It's very helpful to [familiarize yourself with it](http://archieml.org/).

The `spectate download` command downloads and parses the Google Doc, converting it into JSON. For example, the parsed JSON output for [the template doc](https://docs.google.com/document/d/1JV2fVhKWMo1MHIJqL3oq10mRSOrWPO_iRnRkmD92N5g/edit) looks like this:

```json
{
  "headline": "The U.S. and Ivy League schools were late to respond to COVID-19.",
  "date": "October 17, 2019",
  "byline": "By <a href=\"https://www.columbiaspectator.com/contributors/Charlotte-Li\">Charlotte Li</a>\nEdited by <a href=\"https://www.columbiaspectator.com/contributors/Jun-Yi-Zhang\">Jun Yi Zhang</a>",
  "top": [],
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
        "asset": ""
      }
    },
    {
      "type": "text",
      "value": "<i>Charlotte Li is a Graphics deputy editor. She can be contacted at </i><a href=\"mailto:charlotte.li@columbiaspectator.com\"><i>charlotte.li@columbiaspectator.com</i></a><i>.</i>"
    },
    {
      "type": "text",
      "value": "<i>Jun Yi Zhang is a Graphics reporter. She can be contacted at </i><a href=\"mailto:junyi.zhang@columbiaspectator.com\"><i>junyi.zhang@columbiaspectator.com</i></a><i>.</i>"
    }
  ]
}
```

The JSON is stored in the `.posthtmlrc` file in your project, a configuration file for PostHTML. PostHTML is a tool that makes HTML more expressive. For instance, you can use for loops and switch statements in PostHTML. Most importantly, it allows us to access external data (e.g. variables that represent the ArchieML output) inside HTML files. The `.posthtmlrc` output for the template Doc looks like this:

```json
{
  "plugins": {
    "posthtml-include": {
      "root": "./src"
    },
    "posthtml-expressions": {
      "root": "./src/partials",
      "locals": {
        "top": [],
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
              "asset": ""
            }
          },
          {
            "type": "text",
            "value": "<i>Charlotte Li is a Graphics deputy editor. She can be contacted at </i><a href=\"mailto:charlotte.li@columbiaspectator.com\"><i>charlotte.li@columbiaspectator.com</i></a><i>.</i>"
          },
          {
            "type": "text",
            "value": "<i>Jun Yi Zhang is a Graphics reporter. She can be contacted at </i><a href=\"mailto:junyi.zhang@columbiaspectator.com\"><i>junyi.zhang@columbiaspectator.com</i></a><i>.</i>"
          }
        ],
        "headline": "The U.S. and Ivy League schools were late to respond to COVID-19.",
        "date": "October 17, 2019",
        "byline": "By <a href=\"https://www.columbiaspectator.com/contributors/Charlotte-Li\">Charlotte Li</a>\nEdited by <a href=\"https://www.columbiaspectator.com/contributors/Jun-Yi-Zhang\">Jun Yi Zhang</a>",
        "USE_NEWS_NAV": true,
        "USE_EYE_NAV": false,
        "USE_COVER_HED": false,
        "IS_EMBED": false,
        "DOC_URL": "https://docs.google.com/document/d/1JV2fVhKWMo1MHIJqL3oq10mRSOrWPO_iRnRkmD92N5g/edit"
      }
    }
  }
}
```

It looks slightly different than the original ArchieML JSON. The top-level key is "plugins". The values inside of this object tell PostHTML what plugins (i.e. transformations) we want to applly to our HTML. The first plugin is "posthtml-include". The [PostHTML Include](https://github.com/posthtml/posthtml-include) plugin lets us use special `<include>` tags that allow HTML files to "import" other HTML files at specified locations. This is useful for splitting up and reusing snippets of HTML code. The second plugin is "posthtml-expressions". All the ArchieML data gets put into the "locals" object of the "posthtml-expressions" object, since every key of the "locals" object is a variable we can use in the HTML (see [the PostHTML expressions documentation](https://github.com/posthtml/posthtml-expressions#locals)).

Now, take a look at the midsection of `src/index.html`:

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

It [loops](https://github.com/posthtml/posthtml-expressions#loops) through the variable `body` (consult the ArchieML part at the top to see what's in this variable). Each element of the `body` array is called `item`. We then use a [switch statement](https://github.com/posthtml/posthtml-expressions#switch-statement) on the `type` property of every `item` in `body` ([why does `type` exist?](http://archieml.org/#freeform-arrays)).