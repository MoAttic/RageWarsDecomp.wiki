<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--track_spline) | [Up](Home) | [Next](Include--Common--trigger_and_float_value_operations)

# track_transform_keys

Source: `Include/Common/track_transform_keys.h`

## Data

### struct TrackTransformKey

```c
struct TrackTransformKey
```

A camera spline node of a track clip.

Behavior:

- Keys of one clip MUST be ordered by time.

### struct PositionKey

```c
struct PositionKey
```

A keyframe with a position or colour triple and a time.

Behavior:

- Keys MUST be ordered by time.

### struct TrackResourceEntry

```c
struct TrackResourceEntry
```

One cinema directory entry with its ids, name and playback settings.

Behavior:

- Loading a track MUST copy the whole entry into the track context.

## Functions

None.

---

## Related

- Uses: [vector](Include--Common--vector), [types](Include--types)
- Used By: [shared_optionsscreen](Include--Common--shared_optionsscreen), [track_spline](Include--Common--track_spline), [track_tables](Include--Menu--track_tables)
- Related Blobs: none
