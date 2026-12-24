<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--world) | [Up](Home) | [Next](Include--Data--g_unlockgatedlistscreen)

# worldsortentry

Source: `Include/Common/worldsortentry.h`

## Data

### struct WorldSortEntry

```c
struct WorldSortEntry
```

Sort entry pairing an item with its distance.

Behavior:

- World drawing orders its items by the distance.

### struct Def

```c
struct Def
```

Definition record of an actor, seen through its type, flags and id.

Behavior:

- Scene state code reads it to pick switches and pickups.

### struct Panel

```c
struct Panel
```

Scheduler state, laid out like the OSSched record of libultra.

Behavior:

- The scheduler thread keeps its messages, queues, thread and task lists here.

### struct OSScClientWork

```c
struct OSScClientWork
```

Scheduler client list node.

Behavior:

- The scheduler posts retrace messages to the queue of every client.

### struct ImageSet

```c
struct ImageSet
```

Image set descriptor.

Behavior:

- Gives the grid and size of the images of a set.

## Functions

None.

---

## Related

- Uses: [resident_event_handler](Include--Common--resident_event_handler), [sharedplayer](Include--Common--sharedplayer), [types](Include--types)
- Used By: [navigation_actor_search_views](Include--Common--navigation_actor_search_views), [runtime_declarations](Include--Common--runtime_declarations), [scene_updateanddrawworld](Include--Scene--scene_updateanddrawworld)
- Related Blobs: none
