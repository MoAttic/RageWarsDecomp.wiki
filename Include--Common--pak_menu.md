<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--pak_enter_player_options) | [Up](Home) | [Next](Include--Common--pak_player_panel)

# pak_menu

Source: `Include/Common/pak_menu.h`

## Data

### struct PakNotesMenuItem

```c
struct PakNotesMenuItem
```

No docblock yet.

Behavior:

- Holds one 0x28 byte Controller Pak menu item record with its flags word.

### struct Shared_PakMenu

```c
struct Shared_PakMenu
```

No docblock yet.

Behavior:

- Holds the shared menu passed to note enumeration and note selection callbacks, with its state, items, dialog data, player and owner slot.

## Functions

None.

---

## Related

- Uses: [runtime_declarations](Include--Common--runtime_declarations), [sharedplayer](Include--Common--sharedplayer)
- Used By: [frontend_video_mode](Include--Common--frontend_video_mode), [runtime_declarations](Include--Common--runtime_declarations), [pak_load](Include--Menu--pak_load)
- Related Blobs: none
