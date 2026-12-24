<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--pak_enter_player_options) | [Up](Home) | [Next](Include--Common--pak_player_panel)

# pak_menu

Source: `Include/Common/pak_menu.h`

## Data

### struct Shared_PakMenu

```c
struct Shared_PakMenu
```

The menu block of a Controller Pak screen as its callbacks see it.

Behavior:

- Note enumeration and selection callbacks reach the cursor, entries, follow-up dialog, player and controller through it.

Invariants:

- The layout is that of the head of MenuBuildState.

## Functions

None.

---

## Related

- Uses: [runtime_declarations](Include--Common--runtime_declarations), [sharedplayer](Include--Common--sharedplayer)
- Used By: [frontend_video_mode](Include--Common--frontend_video_mode), [runtime_declarations](Include--Common--runtime_declarations), [pak_load](Include--Menu--pak_load)
- Related Blobs: none
