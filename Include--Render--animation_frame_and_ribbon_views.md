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

- Ribbon drawing MUST blend between the two keys by the step.

### struct Animator

```c
struct Animator
```

State of a script driven animator.

Behavior:

- An update MUST run script commands until one has to wait, then keep interpolating toward its targets.

## Functions

None.

---

## Related

- Uses: [effectcontribution](Include--Common--effectcontribution), [sharedplayer](Include--Common--sharedplayer), [types](Include--types)
- Used By: [timed_effect_and_item_menu_views](Include--System--timed_effect_and_item_menu_views), [linked](Source--Ui--Tsmos--Smp--linked), [fx](Source--fx)
- Related Blobs: none
