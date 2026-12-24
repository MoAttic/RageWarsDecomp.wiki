<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--timing_world) | [Up](Home) | [Next](Include--Common--track_transform_keys)

# track_spline

Source: `Include/Common/track_spline.h`

## Data

### struct TrackTimedItemEvent

```c
struct TrackTimedItemEvent
```

No docblock yet.

Behavior:

- Timed track item event with the event time, the side it applies to and an item index.

### struct TriggerStateBitDescriptor

```c
struct TriggerStateBitDescriptor
```

No docblock yet.

Behavior:

- Trigger descriptor with flags, kind, subkind and the index of the persistent trigger state bit.

### struct TrackOverlayNamedEntry

```c
struct TrackOverlayNamedEntry
```

No docblock yet.

Behavior:

- Track overlay entry with three ids, flags and a 52 byte name string.

### struct SplineNode

```c
struct SplineNode
```

No docblock yet.

Behavior:

- Spline control node with a point, its second derivative, a parameter, a weight and the parameter second derivative.

### struct Spline

```c
struct Spline
```

No docblock yet.

Behavior:

- Spline header with a node size and node count followed by the inline spline node array.

### struct TrackOverlayIdEntry

```c
struct TrackOverlayIdEntry
```

No docblock yet.

Behavior:

- Track overlay entry identified by two ids followed by opaque padding.

### struct ScreenRectangle

```c
struct ScreenRectangle
```

No docblock yet.

Behavior:

- Screen rectangle record exposing its x, y, width and height at offset 0x29C.

### struct SplineSource

```c
struct SplineSource
```

No docblock yet.

Behavior:

- Spline source block with a stride and count followed by inline point or weight data.

### struct SplineTable

```c
struct SplineTable
```

No docblock yet.

Behavior:

- Spline table header holding the number of splines it contains.

### struct SplineSourceCursor

```c
struct SplineSourceCursor
```

No docblock yet.

Behavior:

- Read cursor over a spline source viewed as a header, a point array or a weight array.

## Functions

None.

---

## Related

- Uses: [localdecoderange](Include--Common--localdecoderange), [resident_event_handler](Include--Common--resident_event_handler), [runtime_declarations](Include--Common--runtime_declarations), [sharedplayer](Include--Common--sharedplayer), [track_transform_keys](Include--Common--track_transform_keys), [types](Include--types)
- Used By: [teammenu](Include--Menu--teammenu), [Source/Ai/player](Source--Ai--player), [Source/Engine/scene](Source--Engine--scene), [track](Source--Menu--track)
- Related Blobs: none
