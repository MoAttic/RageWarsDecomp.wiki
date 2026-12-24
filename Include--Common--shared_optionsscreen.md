<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--shared_menuselection) | [Up](Home) | [Next](Include--Common--shared_particleinstance)

# shared_optionsscreen

Source: `Include/Common/shared_optionsscreen.h`

## Data

### struct Shared_MenuReply

```c
struct Shared_MenuReply
```

No docblock yet.

Behavior:

- Reply of a menu request that holds the returned value and a ready flag.

### struct Shared_MenuObject

```c
struct Shared_MenuObject
```

No docblock yet.

Behavior:

- Menu owned settings object that exposes eight player settings records and the language byte at fixed offsets.

### struct Shared_MenuData

```c
struct Shared_MenuData
```

No docblock yet.

Behavior:

- Overlaid views of the menu data block that expose either the transient players, reset mode, stage and pause state or the dialog owner and game.

### struct Shared_MenuContext

```c
struct Shared_MenuContext
```

No docblock yet.

Behavior:

- Context of the camera and menu sequence player that holds callbacks, timing, track requests, fade state and queued messages.

## Functions

None.

---

## Related

- Uses: [gameplay_settings](Include--Common--gameplay_settings), [runtime_declarations](Include--Common--runtime_declarations), [session_state](Include--Common--session_state), [shared_gameslot](Include--Common--shared_gameslot), [sharedplayer](Include--Common--sharedplayer), [track_transform_keys](Include--Common--track_transform_keys), [options_types](Include--Menu--options_types), [types](Include--types)
- Used By: [pak_load](Include--Menu--pak_load)
- Related Blobs: none
