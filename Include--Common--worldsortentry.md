<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--world) | [Up](Home) | [Next](Include--Data--g_unlockgatedlistscreen)

# worldsortentry

Source: `Include/Common/worldsortentry.h`

## Data

### struct WorldSortEntry

```c
struct WorldSortEntry
```

No docblock yet.

Behavior:

- Sort entry pairing an item with its distance, used to order world draw items.

### struct Def

```c
struct Def
```

No docblock yet.

Behavior:

- Partial view of a definition record exposing its type, flags at offset 0x4 and id at 0x28.

### struct Panel

```c
struct Panel
```

No docblock yet.

Behavior:

- Scheduler panel with active flag, mode, two label rows with slots, an element block and scheduler client and task list state.

### struct OSScClientWork

```c
struct OSScClientWork
```

No docblock yet.

Behavior:

- Scheduler client list node with a next link and the message queue that receives the client messages.

### struct ImageSet

```c
struct ImageSet
```

No docblock yet.

Behavior:

- Image set descriptor with the column and row counts and the width and height of each image.

## Functions

None.

---

## Related

- Uses: [resident_event_handler](Include--Common--resident_event_handler), [sharedplayer](Include--Common--sharedplayer), [types](Include--types)
- Used By: [navigation_actor_search_views](Include--Common--navigation_actor_search_views), [runtime_declarations](Include--Common--runtime_declarations), [scene_updateanddrawworld](Include--Scene--scene_updateanddrawworld)
- Related Blobs: none
