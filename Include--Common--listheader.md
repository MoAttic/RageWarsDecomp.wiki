<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--lightdata) | [Up](Home) | [Next](Include--Common--listnode)

# listheader

Source: `Include/Common/listheader.h`

## Data

### struct ListLinkHeader

```c
struct ListLinkHeader
```

No docblock yet.

Behavior:

- Header of a doubly linked list of list links, holding the head pointer, the tail pointer and an entry count.

### struct ListHeader

```c
struct ListHeader
```

No docblock yet.

Behavior:

- Untyped list header holding the head pointer, the tail pointer and an entry count.

### struct Lists18

```c
struct Lists18
```

No docblock yet.

Behavior:

- Pair of list headers that separates active entries from inactive entries.

### struct WeightedTable

```c
struct WeightedTable
```

No docblock yet.

Behavior:

- Weighted choice table of 0x68 bytes holding an entry count and up to 24 weighted choices plus a terminating entry.

### struct Trigger

```c
struct Trigger
```

The 20 byte trigger record of a level, also the record a solid face is stored in.

Behavior:

- Holds a mask, the actor, track argument, action and owner, a word with the message state and kind, and the sound, table, entry and level bit bytes.

## Functions

None.

---

## Related

- Uses: [runtime_declarations](Include--Common--runtime_declarations), [sharedplayer](Include--Common--sharedplayer), [types](Include--types)
- Used By: [actionai](Source--Ai--Devices--actionai), [actionhit](Source--Ai--Devices--actionhit), [devicecallback](Source--Ai--Devices--devicecallback), [Source/Ai/Devices/movingai](Source--Ai--Devices--movingai), [portal](Source--Ai--Nav--portal), [engine_link_unit_scale_floats](Source--Data--Engine--engine_link_unit_scale_floats), [g_miniguntext_words](Source--Data--Engine--g_miniguntext_words), [link](Source--Engine--link), [track](Source--Menu--track), [track_angles](Source--Menu--track_angles)
- Related Blobs: none
