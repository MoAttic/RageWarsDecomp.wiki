<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--alsequenceplayer) | [Up](Home) | [Next](Include--Common--animation_pool)

# animation

Source: `Include/Common/animation.h`

## Data

### struct FlickerUpdateState

```c
struct FlickerUpdateState
```

A flicker controller widget of kind 2914.

Behavior:

- Makes the alpha of its target widget flicker around a resting value with up to five timed entries.

### struct MenuFadeWidget

```c
struct MenuFadeWidget
```

A fade controller widget of kind 2912, also the view of the frame and colour widgets it works on.

Behavior:

- The controller zooms its frame widget open and closed and keeps a copy of the item's colours.

### struct Animation

```c
struct Animation
```

A frame animation controller widget of kind 2911.

Behavior:

- Shows a -1 terminated list of frame handles on a target widget, one frame at a time.

## Functions

None.

---

## Related

- Uses: [runtime_declarations](Include--Common--runtime_declarations), [sharedplayer](Include--Common--sharedplayer), [types](Include--types)
- Used By: [teammenu](Include--Menu--teammenu)
- Related Blobs: none
