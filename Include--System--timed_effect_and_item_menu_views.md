<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--System--polytrak2_decodescalarsamples_data) | [Up](Home) | [Next](Include--Texture--archive_image_records)

# timed_effect_and_item_menu_views

Source: `Include/System/timed_effect_and_item_menu_views.h`

## Data

### struct EffectColorContribution

```c
struct EffectColorContribution
```

Color contribution of a timed effect.

Behavior:

- The effect code reads the alpha, auxiliary alpha and color channels through this layout.

### struct GameSprite

```c
struct GameSprite
```

Sprite of an image.

Behavior:

- The sprite code keeps the format, data pointers, size, extents and step of the sprite in this record.

## Functions

None.

---

## Related

- Uses: [hud_effects](Include--Common--hud_effects), [runtime_declarations](Include--Common--runtime_declarations)
- Used By: [fx](Source--fx)
- Related Blobs: none
