Adding a graphic to a Spectate project is essentially inserting a custom HTML file somewhere inside the story.

0. Make sure you have [cloned](https://github.com/graphicsdesk/spectate#cloning-a-spectate-project) the Spectate project.

1. [Open the Google Doc](https://github.com/graphicsdesk/spectate/wiki/API-Documentation#spectate-open-doc) for the Spectate story.

2. Inside the `body` array (anywhere underneath the green text that says `[+body]`), paste a graphic object:

```
{.graphic}
  asset: YOUR_FILE.html
{}
```

3. Run `spectate download` in the project directory.