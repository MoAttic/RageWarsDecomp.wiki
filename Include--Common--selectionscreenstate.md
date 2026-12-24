<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--scene_switch) | [Up](Home) | [Next](Include--Common--self)

# selectionscreenstate

Source: `Include/Common/selectionscreenstate.h`

## Data

### struct SelectionScreenPlayer

```c
struct SelectionScreenPlayer
```

No docblock yet.

Behavior:

- Per-player entry of the selection screen that holds the highlight widget, selection state, current choice and tint timer.

### struct SelectionScreenState

```c
struct SelectionScreenState
```

No docblock yet.

Behavior:

- State of the character selection screen that holds four player entries, header and footer widgets, phase, timer and result.

### struct SlotSelectionLayoutCell

```c
struct SlotSelectionLayoutCell
```

No docblock yet.

Behavior:

- One cell of a slot selection layout that stores a 16-bit resource id.

### struct SlotSelectionLayout

```c
struct SlotSelectionLayout
```

No docblock yet.

Behavior:

- Layout of one slot selection page that holds the kind, cursor, title and three cell and three option ids.

### struct SlotSelectionPlayerConfig

```c
struct SlotSelectionPlayerConfig
```

No docblock yet.

Behavior:

- Player record shown on the slot selection screen with match score counters, active flag, kind, name and rank.

### struct SlotSelectionMenuBlock

```c
struct SlotSelectionMenuBlock
```

No docblock yet.

Behavior:

- The 528-byte menu block at g_profileStatisticsScreen that Frontend_CreateSlotSelectionMenu allocates, with named widget slots, focus and active slot.

## Functions

None.

---

## Related

- Uses: [gameplay_settings](Include--Common--gameplay_settings), [menu_overlay](Include--Common--menu_overlay), [sharedplayer](Include--Common--sharedplayer), [Include/Frontend/frontend](Include--Frontend--frontend), [smp_records](Include--Menu--smp_records), [types](Include--types)
- Used By: [menu_screen_setup](Include--Common--menu_screen_setup), [statepair](Include--Common--statepair), [character_unlocks](Source--Menu--character_unlocks), [Source/Ui/Smos/stream](Source--Ui--Smos--stream)
- Related Blobs: none
