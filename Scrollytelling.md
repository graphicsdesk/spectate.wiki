Firstly, [add a graphic](https://github.com/graphicsdesk/spectate/wiki/Adding-a-Graphic). Add a [key](http://archieml.org/#demo:~:text=Nested%20key%20structure,Use%20dot%2Dnotation%20to%20create%20nested%20objects.) under `asset` called `steps` and make it a [nested array](http://archieml.org/#nested-arrays:~:text=Nested%20arrays,prepend%20its%20name%20with%20a%20period.) of [strings](http://archieml.org/#demo:~:text=%7D-,Arrays%20of%20strings). The markup should look something like this:
```
{.graphic}
  asset: YOUR_FILE.html
  [.steps]
  * Text of first step
  * Text of second step
  []
{}
```

Run `spectate download`. In your asset HTML file, render these steps by using a [for loop](https://github.com/posthtml/posthtml-expressions#loops). Remember that the `item` variable represents the current block of the `[+body]` you're in, and that `[+body]` is a [freeform array](http://archieml.org/#freeform-arrays:~:text=Freeform%20arrays) (i.e. `item.value.asset` is `YOUR_FILE.html`, and `item.value.steps` is the array of step strings you defined in the Google Doc. The loop would look something like this:
```html
<each loop="text in item.value.steps">
  <p>{{{ text }}}</p>
</each>
```

The output of PostHTML would be

