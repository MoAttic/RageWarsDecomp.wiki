<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--menu_match_globals) | [Up](Home) | [Next](Include--Common--menu_options_and_results)

# menu_model_preview

Source: `Include/Common/menu_model_preview.h`

## Data

### struct Pulse

```c
struct Pulse
```

Pulsing highlight state that refers to a light or menu widget and keeps the current animation phase.

Behavior:

- Lets a menu screen pulse one widget without a timer of its own.

### struct MenuModelItem

```c
struct MenuModelItem
```

A model shown in a menu preview, 0xBC bytes, with its placement, motion, model and draw matrices.

Behavior:

- Holds what a menu screen needs to place, spin and draw one model, and screens keep each one in a 0xC0 byte slot.

### struct MenuModelScreen

```c
struct MenuModelScreen
```

The camera record that menu model previews draw with, seen through the fields they read.

Behavior:

- Supplies the view rotation, viewport size and projection matrices that place preview models on screen.

## Functions

None.

---

## Related

- Uses: [model_preview_transform](Include--Common--model_preview_transform), [sharedplayer](Include--Common--sharedplayer), [types](Include--types)
- Used By: [label](Include--Common--label), [menu_screen_setup](Include--Common--menu_screen_setup), [navigation_actor_search_views](Include--Common--navigation_actor_search_views), [runtime_declarations](Include--Common--runtime_declarations), [frontend_address_symbols](Include--Frontend--frontend_address_symbols), [Source/Engine/session](Source--Engine--session), [nodepair](Source--Frontend--nodepair)
- Related Blobs: none
