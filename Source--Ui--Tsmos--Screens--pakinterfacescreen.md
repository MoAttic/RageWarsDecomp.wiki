<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Source--Ui--Tsmos--Screens--match_reason) | [Up](Home) | [Next](Source--Ui--Tsmos--Screens--scenariosetupscreen)

# pakinterfacescreen

Source: `Include/Ui/Tsmos/Screens/pakinterfacescreen.h`, `Source/Ui/Tsmos/Screens/pakinterfacescreen.c`

## Data

### struct PAKNameChar

```c
struct PAKNameChar
```

No docblock yet.

### struct PAKGlobalPlayer

```c
struct PAKGlobalPlayer
```

No docblock yet.

### struct PAKUserWidget

```c
struct PAKUserWidget
```

No docblock yet.

### struct PAKNoteRow

```c
struct PAKNoteRow
```

No docblock yet.

### struct PAKNameWidget

```c
struct PAKNameWidget
```

No docblock yet.

### struct PAKLabel

```c
struct PAKLabel
```

No docblock yet.

### struct PAKInterfacePlayer

```c
struct PAKInterfacePlayer
```

No docblock yet.

### struct PAKSlotState

```c
struct PAKSlotState
```

No docblock yet.

### struct PAKSaveBlock

```c
struct PAKSaveBlock
```

No docblock yet.

### struct PAKStepWord

```c
struct PAKStepWord
```

No docblock yet.

### struct PAKInterfaceScreen

```c
struct PAKInterfaceScreen
```

No docblock yet.

### struct PAKUpdateInfo

```c
struct PAKUpdateInfo
```

No docblock yet.

### struct PAKListItem

```c
struct PAKListItem
```

No docblock yet.

### struct PAKPlayerSetup

```c
struct PAKPlayerSetup
```

No docblock yet.

### struct EngineApp

```c
struct EngineApp
```

No docblock yet.

### struct PAKListTextItem

```c
struct PAKListTextItem
```

No docblock yet.

### struct PAKDialogMessage

```c
struct PAKDialogMessage
```

No docblock yet.

### struct PAKDialogHandler

```c
struct PAKDialogHandler
```

No docblock yet.

## Functions

### PAKInterface_MoveNameCursorBackward

```c
s32 PAKInterface_MoveNameCursorBackward(s32 element, s32 eventId, s32 playerEntryId, s32 selectionPressed);
```

No docblock yet.

### PAKInterface_HandleNextPanelSelection

```c
s32 PAKInterface_HandleNextPanelSelection(s32 unusedWidget, s32 unusedEventId, s32 playerEntryId, s32 selectionPressed, s32 fifth);
```

No docblock yet.

### PAKInterface_HandlePakMenuConfirm

```c
s32 PAKInterface_HandlePakMenuConfirm(s32 element, s32 eventId, s32 packedPlayerEvent, s32 pressState, s32 fifth);
```

No docblock yet.

### PAKInterface_HandlePlayerPanelBack

```c
s32 PAKInterface_HandlePlayerPanelBack(void *element, void *eventId, u16 player);
```

No docblock yet.

### PAKInterface_ActivatePlayerPanelAction

```c
s32 PAKInterface_ActivatePlayerPanelAction(s32 element, s32 eventId, s32 playerEntryId);
```

No docblock yet.

---

## Related

- Uses: [pak_preview_selection](Include--Common--pak_preview_selection), [pak_save_text](Include--Common--pak_save_text), [rg](Include--Common--rg), [Include/Frontend/frontend](Include--Frontend--frontend), [bound](Include--Menu--bound), [menu_item_views](Include--Menu--menu_item_views), [pak_load](Include--Menu--pak_load), [material_color_and_fog_views](Include--Render--material_color_and_fog_views), [data_overlay_sn_records](Include--data_overlay_sn_records), [types](Include--types)
- Used By: [alsequenceplayer](Include--Common--alsequenceplayer), [match_settings](Include--Common--match_settings), [pak_save_text](Include--Common--pak_save_text), [playerai](Source--Ai--playerai), [list](Source--Engine--Cache--list), [pakinterface_updatestartgroup](Source--Ui--Tsmos--pakinterface_updatestartgroup), [screens](Source--Ui--Tsmos--screens)
- Related Blobs: none
