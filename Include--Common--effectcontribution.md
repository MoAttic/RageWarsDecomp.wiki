<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--effect_slot_pool) | [Up](Home) | [Next](Include--Common--format)

# effectcontribution

Source: `Include/Common/effectcontribution.h`

## Data

### struct EffectContribution

```c
struct EffectContribution
```

No docblock yet.

Behavior:

- Accumulates the scale, weight and displacement that one effect contributes, and is reset per effect id.

### struct Shade

```c
struct Shade
```

No docblock yet.

Behavior:

- Packs one color as alpha, blue, green and red bytes.

### struct Blend

```c
struct Blend
```

No docblock yet.

Behavior:

- Describes one swoosh color blend from a start shade to an end shade, with two extra halfword parameters.

### struct CROMSwoosh_t

```c
struct CROMSwoosh_t
```

No docblock yet.

Behavior:

- Defines a swoosh trail with its lifetimes, attached bone matrix, texture, primitive and environment colors, playback mode and a table of color blends.

## Functions

None.

---

## Related

- Uses: [aiprofile](Include--Common--aiprofile), [hud_effects](Include--Common--hud_effects), [sharedplayer](Include--Common--sharedplayer), [small_records](Include--Common--small_records), [vector4f](Include--Common--vector4f), [types](Include--types)
- Used By: [animation_frame_and_ribbon_views](Include--Render--animation_frame_and_ribbon_views), [linktables](Source--Data--Overlays--Actor--linktables), [particle_quad_render_setup](Source--Data--particle_quad_render_setup), [tsmos_setmodeoneflag](Source--Data--tsmos_setmodeoneflag), [geometry](Source--Engine--geometry), [fx](Source--fx), [ovlgame](Source--ovlgame)
- Related Blobs: none
