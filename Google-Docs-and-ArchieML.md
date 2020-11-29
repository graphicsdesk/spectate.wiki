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

All the top-level keys in this JSON object (e.g. `headline`, `body`, `byline`) are available as variables in the `src/index.html` file. Take a look at the midsection of `src/index.html`:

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

It [loops](https://github.com/posthtml/posthtml-expressions#loops) through the `body` variable. `body` is a freeform array: [read about how they work](http://archieml.org/#freeform-arrays:~:text=Freeforms%20are%20a%20third%20type%20of,control%20over%20presentation%20from%20within%20ArchieML.). Each element of the `body` array is called `item`. We then use a [switch statement](https://github.com/posthtml/posthtml-expressions#switch-statement) on the `type` property of every `item` in `body`.