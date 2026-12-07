---
layout: post
title: "A writing reference for this blog"
tags: ["reference"]
description: "Copyable examples of footnotes, section links, code, math, figures, and other formatting in the Klisé theme."
usemathjax: true
---

I keep this page open when writing a post. The contents below double as a live example of Kramdown's automatic table of contents.

* Contents
{:toc}

## Start a post

Save the file as `_posts/YYYY-MM-DD-short-title.md`. This blog takes the date from the filename and uses the slug for the URL. The following is a complete starter file. The layout supplies the page title, so start the body with a paragraph.

````markdown
---
layout: post
title: "Notes on interpolation"
tags: ["write-up"]
description: "A worked example of polynomial interpolation."
usemathjax: true
---

A polynomial of degree one is a good place to start.

## A worked example
````

Include `usemathjax: true` in posts with equations. The `description` appears in the blog's search data and sharing metadata. To label a work in progress on the regular blog, use a quoted title such as `"[DRAFT] Notes on interpolation"`. Run `bundle exec jekyll serve` from the repository root to preview edits. [Jekyll's post documentation](https://jekyllrb.com/docs/posts/)

## Headings, jump links, and contents

Use `##` for sections, `###` for subsections, and `####` for smaller divisions. Hover over one of these headings to get its permalink. For a link you'll reuse, give the heading an explicit ID so you can change its wording later.

```markdown
[Jump to the notation](#notation).

### Symbols at a glance
{: #notation .no_toc}
```

[Jump to the notation](#notation). The `.no_toc` class keeps that heading out of the contents list. To generate the list at the top of this page, put these two lines after the opening paragraph. [Kramdown's table of contents syntax](https://kramdown.gettalong.org/converter/html.html#automatic-table-of-contents-generation)

```markdown
* Contents
{:toc}
```

## Inline formatting and lists

| To write | Source | Result |
|:---|:---|:---|
| Emphasis | `*first guess*` | *first guess* |
| Strong emphasis | `**final answer**` | **final answer** |
| A crossed-out guess | `~~17~~ 19` | ~~17~~ 19 |
| A variable or filename | `` `samples.csv` `` | `samples.csv` |
| Literal punctuation | `\*literal stars\*` | \*literal stars\* |
| Highlighted text | `<mark>check the sign</mark>` | <mark>check the sign</mark> |
| A keyboard shortcut | `<kbd>Ctrl</kbd> + <kbd>F</kbd>` | <kbd>Ctrl</kbd> + <kbd>F</kbd> |

Leave a blank line between paragraphs. For a deliberate line break inside a paragraph, use `<br>`. For a horizontal divider, put `---` on a line with a blank line above and below it.

Use numbered lists for steps, indent bullets under the step they belong to, and use checkboxes for work in progress. Edit the `x` in the source to tick a box.

```markdown
1. Choose two points.
   - Write down their coordinates.
2. Draw the line.

- [x] Check the arithmetic
- [ ] Add the diagram
```

1. Choose two points.
   - Write down their coordinates.
2. Draw the line.

- [x] Check the arithmetic
- [ ] Add the diagram

## Links, citations, and footnotes

For a link you cite more than once, give the URL a name. For an aside, put a footnote marker after the sentence and write the definition anywhere in the post. The rendered note gets a number and a link back to the sentence. [Kramdown's footnote syntax](https://kramdown.gettalong.org/syntax.html#footnotes)

```markdown
I keep the [syntax guide][syntax] handy.[^aside]

[syntax]: https://kramdown.gettalong.org/quickref.html
[^aside]: The examples fit on one page, which helps when I forget a delimiter.
```

I keep the [syntax guide][syntax] handy.[^aside]

[syntax]: https://kramdown.gettalong.org/quickref.html
[^aside]: The examples fit on one page, which helps when I forget a delimiter.

For another post on this blog, pass its filename without `.md` to `post_url`. For a local file, `link` takes its path from the repository root and checks that it exists at build time. [Jekyll's link tags](https://jekyllrb.com/docs/liquid/tags/#links)

{% raw %}
```markdown
[The UIUCTF write-up]({% post_url 2023-07-04-uiuctf-23 %})
[Open the screenshot]({% link assets/posts/uiuctf/factordb.png %})
```
{% endraw %}

[The UIUCTF write-up]({% post_url 2023-07-04-uiuctf-23 %}) · [Open the screenshot]({% link assets/posts/uiuctf/factordb.png %})

## Equations and notation

With `usemathjax: true`, use double dollar signs for inline and display math. Keep an inline expression in its sentence. Give a display equation its own paragraph, with the delimiters on separate lines.

```markdown
For $$f(x)=1+x$$, evaluating at $$x=2$$ gives

$$
f(2) = 1 + 2 = 3.
$$
```

For $$f(x)=1+x$$, evaluating at $$x=2$$ gives

$$
f(2) = 1 + 2 = 3.
$$

### Symbols at a glance
{: #notation .no_toc}

A definition list works well for two or three symbols. Put each term on its own line and start its definition with a colon. An abbreviation definition adds a tooltip wherever that abbreviation appears in the prose.

```markdown
$$x$$
: The point where we evaluate the polynomial.

$$f(x)$$
: The value at that point.

A GRS code uses a multiplier at each evaluation point.

*[GRS]: Generalised Reed–Solomon
```

$$x$$
: The point where we evaluate the polynomial.

$$f(x)$$
: The value at that point.

A GRS code uses a multiplier at each evaluation point.

*[GRS]: Generalised Reed–Solomon

## Code, output, and literal Liquid

Label a fence with the language. Use `python` for Python snippets, `bash` for shell commands, or `text` for output. To show a triple-backtick example *including its fences*, wrap it in four backticks.

````markdown
```python
def evaluate(x):
    return 1 + x
```
````

```python
def evaluate(x):
    return 1 + x
```

Give output its own block so readers can copy the code separately. Stick to ordinary fences here. The theme's HTML compression breaks the nested code blocks that Jekyll generates with `linenos`.

````markdown
```text
evaluate(2) returned 3
```
````

```text
evaluate(2) returned 3
```

Jekyll evaluates Liquid even inside code fences. To show an expression literally, wrap the example in a Liquid `raw` block. Pasting this into a post displays the braces and the words `page.title`.

````text
{{ "{% raw" }} %}
```liquid
{% raw %}{{ page.title }}{% endraw %}
```
{{ "{% endraw" }} %}
````

## Tables and wide results

Use a table when a reader needs to look up a value. The colons in the separator row set the alignment. For a wide table, the theme's `overflow-table` wrapper allows horizontal scrolling. The `markdown="1"` attribute lets the Markdown table render inside the HTML wrapper.

```markdown
<div class="overflow-table" markdown="1">

| Point | Value |
|:------|------:|
| 0     | 1     |
| 2     | 3     |

</div>
```

<div class="overflow-table" markdown="1">

| Point | Value |
|:------|------:|
| 0     | 1     |
| 2     | 3     |

</div>

## Quotes and collapsible hints

A blockquote works well for a short problem statement. Prefix each paragraph with `>` and use a lone `>` between paragraphs for a longer quote.

```markdown
> Find the line through the two marked points.
```

> Find the line through the two marked points.

For a hint, spoiler, or long calculation, use `<details>`. The summary stays visible. Leave a blank line after the summary so Kramdown can parse the body.

```markdown
<details markdown="1">
<summary>Show the arithmetic</summary>

The slope is $$\frac{3-1}{2-0}=1$$.

</details>
```

<details markdown="1">
<summary>Show the arithmetic</summary>

The slope is $$\frac{3-1}{2-0}=1$$.

</details>

## Images and captions

Keep a post's images together under `assets/posts/`. For a plain image, the text in brackets supplies its alt text. For a caption, use a figure. The theme centers the image and styles the caption underneath.

{% raw %}
```markdown
![FactorDB result for the UIUCTF challenge]({% link assets/posts/uiuctf/factordb.png %})
```

```html
<figure>
  <img src="{% link assets/posts/uiuctf/factordb.png %}"
       alt="FactorDB result for the UIUCTF challenge">
  <figcaption>The factorisation lookup from the UIUCTF write-up.</figcaption>
</figure>
```
{% endraw %}

<figure>
  <img src="{% link assets/posts/uiuctf/factordb.png %}"
       alt="FactorDB result for the UIUCTF challenge">
  <figcaption>The factorisation lookup from the UIUCTF write-up.</figcaption>
</figure>

For a thumbnail that opens the full image, nest the image inside a link. The inline attribute list sets its width in pixels.

{% raw %}
```markdown
[![FactorDB result]({% link assets/posts/uiuctf/factordb.png %}){: width="320"}]({% link assets/posts/uiuctf/factordb.png %})
```
{% endraw %}

[![FactorDB result]({% link assets/posts/uiuctf/factordb.png %}){: width="320"}]({% link assets/posts/uiuctf/factordb.png %})

## Responsive video

For a recording, replace `VIDEO_ID` with the video's ID and describe the recording in the iframe title. The theme's `embed-responsive` class keeps the player at a 16∶9 aspect ratio as the page narrows.

```html
<div class="embed-responsive">
  <iframe src="https://www.youtube-nocookie.com/embed/VIDEO_ID"
          title="Walkthrough of the interpolation example"
          loading="lazy" allowfullscreen></iframe>
</div>
```
