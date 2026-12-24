<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Menu--teammenu) | [Up](Home) | [Next](Include--Menu--track_types)

# track_tables

Source: `Include/Menu/track_tables.h`

## Data

### struct Shared_TrackClip

```c
struct Shared_TrackClip
```

A track clip with its key stride and count followed by transform keys.

Behavior:

- Provides the transform keys of a camera or object track, which playback steps through.

### struct Shared_TrackCues

```c
struct Shared_TrackCues
```

A track cue table with its stride and count followed by position keys.

Behavior:

- Provides the cue positions of a track, which playback reads to trigger events.

### struct Shared_TrackTable

```c
struct Shared_TrackTable
```

A track table with its stride and count followed by resource entries.

Behavior:

- Lists the resources of a track, which playback looks up by index.

## Functions

None.

---

## Related

- Uses: [track_transform_keys](Include--Common--track_transform_keys)
- Used By: [track](Source--Menu--track)
- Related Blobs: none
