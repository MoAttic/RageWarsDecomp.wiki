<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--navigation_node_and_route_views) | [Up](Home) | [Next](Include--Common--numberpadscreen)

# note_state

Source: `Include/Common/note_state.h`

## Data

### struct SceneFrameItemReference

```c
struct SceneFrameItemReference
```

A 32 byte scene frame item reference.

Behavior:

- Queues MUST move it as a whole.

### struct NoteState

```c
struct NoteState
```

Controller Pak directory fields of one note.

Behavior:

- A note with a zero size MUST be treated as empty.

## Functions

None.

---

## Related

- Uses: [resident_event_handler](Include--Common--resident_event_handler), [runtime_declarations](Include--Common--runtime_declarations), [types](Include--types)
- Used By: [navigation_actor_search_views](Include--Common--navigation_actor_search_views), [pak_save_text](Include--Common--pak_save_text), [runtime_declarations](Include--Common--runtime_declarations), [pak_directory_views](Include--Menu--pak_directory_views), [scene_dispatchandrecyclequeuedtriggers](Include--Ovlgame--scene_dispatchandrecyclequeuedtriggers)
- Related Blobs: none
