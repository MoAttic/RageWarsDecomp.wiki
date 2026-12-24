<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Frontend--screen) | [Up](Home) | [Next](Include--Frontend--widget_layouts)

# text_render

Source: `Include/Frontend/text_render.h`

## Data

### struct TextWidget

```c
struct TextWidget
```

A text widget: the common tree links, bounds and transform followed by the text styles and string.

Behavior:

- Holds the string, fonts, styles and alignment of a text widget, which the text renderer reads to queue its glyphs.

### struct TextSprite

```c
struct TextSprite
```

One queued glyph, with its resolved position, dimensions and packed colour.

Behavior:

- Records a glyph that is waiting to be drawn, so the text renderer can flush the whole queue at once.

## Functions

None.

---

## Related

- Uses: [widget_tree](Include--Common--widget_tree)
- Used By: [combine](Source--Menu--Gfx--combine), [Source/Menu/Gfx/image](Source--Menu--Gfx--image)
- Related Blobs: none
