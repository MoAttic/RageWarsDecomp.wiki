<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Menu--track_tables) | [Up](Home) | [Next](Include--Menu--widget_records)

# track_types

Source: `Include/Menu/track_types.h`

## Data

### struct SharedTrackObjectPrefix

```c
struct SharedTrackObjectPrefix
```

The leading 0x54 bytes of a track object, with its position at offset 8.

Behavior:

- Gives track playback the position of a tracked object.

### struct SharedTrackObject

```c
struct SharedTrackObject
```

A tracked object with its prefix and its yaw.

Behavior:

- Holds the position and facing that track playback writes for an object.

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

- Uses: [sharedplayer](Include--Common--sharedplayer), [types](Include--types)
- Used By: none
- Related Blobs: none
