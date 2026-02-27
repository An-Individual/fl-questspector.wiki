State and Task descriptions have some limited support for Markdown formatting. You're most likely to encounter this when trying to create separate paragraphs or indentations where it is likely frustrating an annoying you by thwarting your efforts. The main thing to know is that the parser separates things by double return characters. This is useful when writing the quests because it means you can add single returns to break up long paragraphs without those returns affecting the result. You need to add a second return before the parser will start a new paragraph.

In addition to this, the parser supports the following.

# Text Decoration

The simplest feature. Here are the supported decorations.

| Feature | Format | Result |
|:-------:|:------:|:------:|
| Bold | `**text**` | **text** |
| Italic | `*text*` | *text* |
| Strike-through | `~~text~~` | ~~text~~ |

These can be combined so `~~***text***~~` would apply all three like this: ~~***text***~~

# Lists

You can create unordered lists with `*`, `-`, or `+` characters. To create sub items just use more, or fewer spaces of white space before the bullet marker. As long as all the items you expect to be at the same level have the same number of spaces you should get the results you expect. For example.

```
- Item 1
  - Item 2
- Item 3
```

Becomes:

- Item 1
  - Item 2
- Item 3

# Headers

I do not recommend using them, but the parser does recognize headers defined by `#` characters. The number of `#` in a row determines which level of header it is. For example:

```
# Heading 1
## Heading 2
### Heading 3
```

And so on up to Heading 6. However, the page doesn't currently have CSS definitions beyond `h1` and the descriptions are meant to be small enough that they shouldn't include headings.