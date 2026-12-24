<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--System--polytrak2_decodescalarsamples_data) | [Up](Home) | [Next](Include--Texture--archive_image_records)

# timed_effect_and_item_menu_views

Source: `Include/System/timed_effect_and_item_menu_views.h`

## Data

### struct EffectColorContribution

```c
struct EffectColorContribution
```

Animator read as a menu model color contribution.

Behavior:

- The color channels MUST count only while the animator alpha is nonzero; the scalar value always counts.

### struct GameSprite

```c
struct GameSprite
```

Loaded sprite image.

Behavior:

- Sprite drawing MUST use the format and data pointers that match the stored size.

## Functions

None.

---

## Related

- Uses: [hud_effects](Include--Common--hud_effects), [runtime_declarations](Include--Common--runtime_declarations), [animation_frame_and_ribbon_views](Include--Render--animation_frame_and_ribbon_views)
- Used By: [fx](Source--fx)
- Related Blobs: none
