<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--struct_fade_meter_record) | [Up](Home) | [Next](Include--Common--texture)

# textlayermetrics

Source: `Include/Common/textlayermetrics.h`

## Data

### struct LayeredText

```c
struct LayeredText
```

No docblock yet.

Behavior:

- Layered text entry with a mode, flags, spacing and a per language array of message strings.

### struct StyledMenuTextPanel

```c
struct StyledMenuTextPanel
```

No docblock yet.

Behavior:

- Styled menu text panel with selected index, screen position, entry list and count, alpha and fade, shadow state and bounds data.

### struct PreviewWidget

```c
struct PreviewWidget
```

No docblock yet.

Behavior:

- Menu preview widget with a position and depth, a direction vector and a size.

### struct MenuCharacterPreviewState

```c
struct MenuCharacterPreviewState
```

No docblock yet.

Behavior:

- Character preview state in a menu holding the selection, a preview widget, an embedded actor, an active flag and a size.

### struct PakMenuVirtualNode

```c
struct PakMenuVirtualNode
```

No docblock yet.

Behavior:

- Controller Pak menu node with a virtual function table pointer at offset 0x14 and a link to the next node.

## Functions

None.

---

## Related

- Uses: [aiprofile](Include--Common--aiprofile), [level_actor](Include--Common--level_actor), [session_state](Include--Common--session_state), [built_menu](Include--Menu--built_menu), [option_and_text_layer_views](Include--Menu--option_and_text_layer_views), [types](Include--types)
- Used By: [frontend_video_mode](Include--Common--frontend_video_mode), [respawn_menu_actor](Include--Common--respawn_menu_actor), [timing_world](Include--Common--timing_world), [optioneditstate](Include--Menu--optioneditstate), [player_settings_text](Include--Menu--player_settings_text)
- Related Blobs: none
