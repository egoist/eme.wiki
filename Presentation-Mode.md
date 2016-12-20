**Removed**

---

Since: `v0.8`<br>
Shortcut: <kbd>CMD/Ctrl + K</kbd>

---

Presentations in EME are simple markdown too, except each slide is sperated by `\n\n---\n\n`, for example:

```markdown
# title 1
# subtitle 1

hello world!

---

# title 2
## subtitle 2

good bye world!
```

This is a valid presentation, it has two slides and can be rendered to:

![preview 1](http://ww4.sinaimg.cn/large/a15b4afegw1f72xxyqu9dj21ag0zcwhi.jpg)

---

## Customize

You can customize the slides behavior and look by using [front-matter format](https://jekyllrb.com/docs/frontmatter/):

```markdown
---
align: right
---
# title 1
# subtitle 1

hello world!
```

And it turns to be:

![preview 2](http://ww4.sinaimg.cn/large/a15b4afegw1f72y2ygewij21ag0zcju6.jpg)

## Configs

The properties you can configure via front-matter:

|name|default value|description|
|---|---|---|
|align|center|How to align the contents, could be `top` `left` `right` or combine two of them|
|animation|slide|How to transit each slide, available values: `slide` `zoom` `fade` `bounce`|