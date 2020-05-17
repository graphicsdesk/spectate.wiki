Adding a graphic to a Spectate project is essentially inserting a custom HTML file somewhere inside the story.

0. Make sure you have [cloned](https://github.com/graphicsdesk/spectate#cloning-a-spectate-project) the Spectate project.

1. [Open the Google Doc](https://github.com/graphicsdesk/spectate/wiki/API-Documentation#spectate-open-doc) for the Spectate story.

2. Inside the `body` array (anywhere underneath the green text that says `[+body]`), paste a graphic object:

```
{.graphic}
  asset: YOUR_FILE.html
{}
```

(Replace `YOUR_FILE.html` with the filename of an HTML inside the `src/` directory.)

3. Run `spectate download` in the project directory.

4. In `src/index.html`, find the switch statement inside `<div class="story">` (should be around line 45). Find the graphic case (`<case n="'graphic'">`). Add a new `<if>` statement next to the existing ones. It should be of the form:

```
<if condition="item.value.asset === 'YOUR_FILE.html`'">
  <include src="YOUR_FILE.html"></include>
</if>
```

5. [Start the development server](https://github.com/graphicsdesk/spectate#usage). The graphic should now show up on the page where you put it in the Google Doc.