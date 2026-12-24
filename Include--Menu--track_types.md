<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Menu--track_tables) | [Up](Home) | [Next](Include--Menu--widget_records)

# track_types

Source: `Include/Menu/track_types.h`

## Data

### struct SharedTrackObjectPrefix

```c
struct SharedTrackObjectPrefix
```

The first 0x50 bytes of a level actor, which track playback saves and restores.

Behavior:

- Gives track playback the position of a tracked actor and a block to put back afterwards.

### struct SharedTrackObject

```c
struct SharedTrackObject
```

A level actor as track playback reads it: its saved prefix, scale, rotation and yaw.

Behavior:

- Holds the position and facing that track playback reads for an actor.

### struct SharedTrackCamera

```c
struct SharedTrackCamera
```

A tracked camera with its distance, pitch and position.

Behavior:

- Holds the camera placement that track playback writes each frame.

## Functions

None.

---

## Related

- Uses: [sharedplayer](Include--Common--sharedplayer), [vector4f](Include--Common--vector4f), [types](Include--types)
- Used By: none
- Related Blobs: none
