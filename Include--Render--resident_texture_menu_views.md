<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Render--rangenode) | [Up](Home) | [Next](Include--Render--sequence_prompt_state_views)

# resident_texture_menu_views

Source: `Include/Render/resident_texture_menu_views.h`

## Data

### struct ResidentSlot

```c
struct ResidentSlot
```

Resident texture menu state from its override switch on.

Behavior:

- Lets code reach the override switch, the loaded resource and the frame count of the texture viewer.

### struct ResidentEntry

```c
struct ResidentEntry
```

Resident texture menu state from its loaded resource on.

Behavior:

- Lets code reach the loaded resource and the first palette word.

### struct SelectionTextLoadApplyArtsendTextureOverride

```c
struct SelectionTextLoadApplyArtsendTextureOverride
```

Resident texture menu state from its resource word to its texture storage.

Behavior:

- The text load compares the value and returns the storage as the alternative texture.

### struct FrontendInputSelector

```c
struct FrontendInputSelector
```

Frontend action mapping selected by g_artsendActionMappingSelection.

Behavior:

- The frontend maps its buttons by the mode and the two buttons of the selector.

### struct ArtsendTextureMenuState

```c
struct ArtsendTextureMenuState
```

The us-rev1 resident texture menu state, 0x21BC bytes.

Behavior:

- The texture viewer keeps its selection, loaded entry, overrides and tables in this record.

### struct ArtsendTextureSelection

```c
struct ArtsendTextureSelection
```

Selection of the texture viewer.

Behavior:

- Gives the selected index and value and whether the selection changed.

## Functions

None.

---

## Related

- Uses: [residentstate](Include--Common--residentstate), [round_session](Include--Common--round_session), [sequence_prompt_state_views](Include--Render--sequence_prompt_state_views)
- Used By: [Source/Engine/session](Source--Engine--session), [simppool](Source--Engine--simppool), [tengine](Source--Engine--tengine), [textload](Source--Engine--textload)
- Related Blobs: none
