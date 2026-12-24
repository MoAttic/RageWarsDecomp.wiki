<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--track_spline) | [Up](Home) | [Next](Include--Common--trigger_and_float_value_operations)

# track_transform_keys

Source: `Include/Common/track_transform_keys.h`

## Data

### struct TrackTransformKey

```c
struct TrackTransformKey
```

No docblock yet.

Behavior:

- Transform keyframe of a track exposing the key time at offset 0x1C.

### struct PositionKey

```c
struct PositionKey
```

No docblock yet.

Behavior:

- Position keyframe with x, y and z coordinates, a padding float and a key time.

### struct TrackResourceEntry

```c
struct TrackResourceEntry
```

No docblock yet.

Behavior:

- Track resource entry with ids, flags, a scale, an aspect ratio and two setting words copied into the track context.

## Functions

None.

---

## Related

- Uses: [types](Include--types)
- Used By: [shared_optionsscreen](Include--Common--shared_optionsscreen), [track_spline](Include--Common--track_spline), [track_tables](Include--Menu--track_tables)
- Related Blobs: none
