This page contains detailed API reference documentation.

## Table of contents

* [Spectate config](#spectate-config)
* [Run time](#run-time)
  * [Article hoisting](#article-hoisting)
* [Spectate commands](#spectate-commands)
  * [`spectate create`](#spectate-create)
  * [`spectate init`](#spectate-init)
  * [`spectate download`](#spectate-download)
  * [`spectate open-doc`](#spectate-open-doc)
  * [`spectate publish`](#spectate-publish)
    * [AWS setup](#aws-setup)
* [Google Docs and Spectate](#google-docs-and-spectate)
  * [Doc-download configuration](#doc-download-configuration)
* [Glossary](#glossary)

## Spectate config

A Spectate project can be configured through the `spectate` field in its `package.json`. Currently, there are 3 configuration settings for the page UI:
* `USE_NEWS_NAV`: Show a News navbar (a navbar with just the CDS logo)
* `USE_EYE_NAV`: Show an Eye navbar (a navbar with the Eye logo and standard links)
* `USE_COVER_HED`: Sort of a legacy Spectate feature. Puts the headline on a cover ([example](https://www.columbiaspectator.com/eye-lead/2019/11/26/in-2015-union-theological-seminary-announced-it-would-sell-its-air-rights-students-feel-it-sold-its-values-too/).)

Two other configuration keys, `IS_EMBED` and `DOC_URL`, are explained in the [`spectate create`](#spectate-create) and [`spectate init`](#spectate-init) sections, respectively.

## Run time

### Article hoisting

Even though we can directly put HTML and text into our content management system Ellipsis, all of it is pushed deep into various nested container and grid elements. Below is a screenshot of the element structure of a general story on columbiaspectator.com. The story doesn't start until the `<article>` node at the bottom.

![image](https://user-images.githubusercontent.com/15334952/103104914-4c586700-45f8-11eb-87a0-ca0bf7aa84ff.png)

Spectate HTML gets pushed into those containers too, and it seriously messes up the styling and layout of a story.

As seen in the screenshot, the uppermost structure of a columbiaspectator.com story looks like this:

```html
<div id="pb-root">
  <section id="top"> ... </section>
  <section id="main">
    ...
      <article> ... </article>
    ...
  </section>
  <section id="bottom"> ... </section>
</div>
```

`div#pb-root` doesn't impose any styling constraints. `section#main` is where it starts getting annoying. Thus, every Spectate project contains a few lines of code that implements "article hoisting": when the page loads, the uppermost container `section#main` is directly replaced with the inner `article` node. The structure becomes:
```html
<div id="pb-root">
  <section id="top"> ... </section>
  <article> ... </article>
  <section id="bottom"> ... </section>
```

This almost completely reduces style and layout conflicts that used to result from Spectate projects being stored in deeply nested containers. The hoisting function, [`hoistArticle()`](https://github.com/graphicsdesk/spectate/blob/master/templates/default/src/scripts/page.js#L32), is run only when `section#main` exists, which is detected using [`requestAnimationFrame()`](https://developer.mozilla.org/en-US/docs/Web/API/window/requestAnimationFrame).

## Spectate commands

### `spectate create`

<pre>
$ spectate create [<var>template-option</var>]
</pre>

There is one template option, `embed`. All it does is set `IS_EMBED` to true in the Spectate config, which prevents [article hoisting](#article-hoisting). Embeds are projects that are not standalone pages, projects that should just be left as embedded HTML in the Arc story ([example](https://www.columbiaspectator.com/news/2020/03/25/as-majors-case-awaits-trial-experts-say-public-urgency-has-led-to-unfair-treatment-of-youth-suspects)). When publishing embeds, just copy the HTML build into an HTML block an Arc. The contents of `<head>` will get server-side-rendered into a heightless `<p>`, and, for some reason, the non-text-element-having `<p>` will have ineffectual margins.

### `spectate init`

It first asks for a slug which must be the name of an existing `graphicsdesk` repository.

It then asks for a Google Docs link. If the link is valid, sets it to `DOC_URL` in the Spectate config.

### `spectate download`

<pre>
$ spectate download
</pre>

Runs `/process/download-doc.js`, which lives in your project, with keys stored in the Spectate directory. The script downloads the Google Doc and processes its contents with ArchieML.

The **ArchieML** output is prettified and written to `/data/doc.json`. Sometimes you may want to import variables stored in the Google Doc to the script, but this may be a bad idea if your doc is large because it would be put into the JavaScript build. I basically just have this file to debug formatting errors from the doc download.

The ArchieML output is also stored in the PostHTML config (`.posthtmlrc`) as the [`locals` object](https://github.com/posthtml/posthtml-expressions#options) for the [Expressions plugin](https://github.com/posthtml/posthtml-expressions). (When changing locals for posthtml-expressions, live reload [seems](https://github.com/parcel-bundler/parcel/issues/2317) to only invalidate the cache of `.posthtmlrc` and not JavaScript configs.)

The **PostHTML** [Expressions](https://github.com/posthtml/posthtml-expressions) plugin isn't meant to be very smart. Consider this code block, which should only render multiple paragraphs if the [local](https://github.com/posthtml/posthtml-expressions#locals) `text` [exists](https://stackoverflow.com/questions/5113374/javascript-check-if-variable-exists-is-defined-initialized) (which is determined by whether the `text` variable exists in the Google Doc).

```html
<if condition="typeof text !== 'undefined'">
  <each loop="item in text.split('\n')">
    <p>{{ item }}</p>
  </each>
</if>
```

The `expressions` plugin will throw `TypeError: Cannot read property 'split' of undefined`. The `if` block only considers whether some HTML should be included, not whether it should be processed, so `expressions` will still try to split the undefined value.

To conditionally include a variable based on its existence in the Google Doc, you have to manually add a default value for the `download-doc.js` script (see [Docs Configuration](#docs-configuration)).

Note that setting the default value of `text` to `null` in the previous example will still lead to the error `TypeError: Cannot read property 'split' of null` for the same reason as above. The default value of a local should be set considering the operations that it must go through (e.g. empty string if splitting, empty array if looping).

```html
<!-- text default was set to '' -->
<if condition="text.length > 0">
  <each loop="item in text.split('\n')">
    <p>{{ item }}</p>
  </each>
</if>
```

You could also account for the operation in an expression, but you might risk repeating code.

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

Keep in mind that this only works for surface-level locals, not nested ones, because I am [shallow cloning](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax) default locals with the ArchieML output and the config.

### `spectate open-doc`

Make sure you have run `spectate update` and you are in the directory of a Spectate project.

Running `spectate open-doc` will open the Google Doc that powers the Spectate project you're in.

### `spectate publish`

#### AWS setup

Part of publishing is uploading static assets (like stylesheets, scripts, and sometimes images) to Amazon Web Services' Simle Storage Service (S3). For that to work, write a new file at `~/.aws/credentials` with the contents below:

<pre>
[spectate]
aws_access_key_id = <var>YOUR_ACCESS_KEY_ID</var>
aws_secret_access_key = <var>YOUR_SECRET_ACCESS_KEY</var>
</pre>

See [this doc](https://docs.google.com/document/u/1/d/1C6WPRpabD6YXjQK3VnvjGy02fgxaARHbJTirm3Rzf8I/edit) for your access key (a dep can share you on this).

Run `cat ~/.aws/credentials`. If the output is the contents of the file you just made, you should now be able to run any publish command.

## Google Docs and Spectate

### ArchieML

Google Docs are written in a markup language called [ArchieML](http://archieml.org/). You should check out [their syntax and reason for existence](http://archieml.org/).

Docs are downloaded. Their text is then parsed and formatted. The output data is written as locals in the PostHTML config.

### Docs Configuration

It is possible to configure defaults for the [locals object](https://github.com/posthtml/posthtml-expressions#options), as well as the formatter for `doc-to-archieml`. This can be done though a `docs.config.js` file.

```
module.exports = {
  defaultLocals: { ... }, // top: [] and body: [] are always defaults
  formatter: function(textRun) { ... return content; },
};
```

## Glossary

#### Slug

A slug is a really short (1 – 4 words) label for an article. It consists of lowercase words connected by hyphens. Examples: property-acquisition, cd7-election-contributions, nypd-complaints-data.