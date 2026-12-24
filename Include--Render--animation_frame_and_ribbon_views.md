<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Placeplayerlight--placeplayerlight) | [Up](Home) | [Next](Include--Render--material_color_and_fog_views)

# animation_frame_and_ribbon_views

Source: `Include/Render/animation_frame_and_ribbon_views.h`

## Data

### struct Morph

```c
struct Morph
```

Morph state of a ribbon.

Behavior:

- Ribbon drawing reads the blends, the two keys, the scales and the step of the morph through this layout.

### struct Animator

```c
struct Animator
```

State of a script driven animator.

Behavior:

- The animator keeps its mode, time, script position and the value, alpha and color it moves between in this record.

## Functions

None.

---

## Related

- Uses: [effectcontribution](Include--Common--effectcontribution), [sharedplayer](Include--Common--sharedplayer), [types](Include--types)
- Used By: [linked](Source--Ui--Tsmos--Smp--linked), [fx](Source--fx)
- Related Blobs: none
