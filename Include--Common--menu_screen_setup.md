<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--menu_screen_elements) | [Up](Home) | [Next](Include--Common--menu_ui_providers)

# menu_screen_setup

Source: `Include/Common/menu_screen_setup.h`

## Data

### struct SetupModelVector

```c
struct SetupModelVector
```

No docblock yet.

Behavior:

- Model coordinate vector viewed either as three floats or as three 32-bit words, so native calls copy the exact bits.

### struct SetupScreenModel

```c
struct SetupScreenModel
```

No docblock yet.

Behavior:

- One 192-byte model preview record of the setup screen, viewed as initial transform or raw bytes.

### struct SetupScreen

```c
struct SetupScreen
```

No docblock yet.

Behavior:

- Setup screen state with its window, five model preview records, widget lists, selection, category and pulse phase.

## Functions

None.

---

## Related

- Uses: [menu_model_preview](Include--Common--menu_model_preview), [model_preview_transform](Include--Common--model_preview_transform), [selectionscreenstate](Include--Common--selectionscreenstate), [sharedplayer](Include--Common--sharedplayer), [Include/Frontend/frontend](Include--Frontend--frontend), [types](Include--types)
- Used By: [frontend_address_symbols](Include--Frontend--frontend_address_symbols), [Source/Frontend/menu](Source--Frontend--menu)
- Related Blobs: none
