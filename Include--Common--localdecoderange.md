<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--loadout) | [Up](Home) | [Next](Include--Common--manager)

# localdecoderange

Source: `Include/Common/localdecoderange.h`

## Data

### struct Anim

```c
struct Anim
```

No docblock yet.

Behavior:

- Tracks playback of one animation, with the current and next frame, frame count, blend flag and resource pointer.

### struct Pack

```c
struct Pack
```

No docblock yet.

Behavior:

- Header of a packed resource holding an entry count followed by the offset of each entry.

### struct CGameAnimateState_t

```c
struct CGameAnimateState_t
```

No docblock yet.

Behavior:

- Playback state of a game animation with a float time, current and next frame, frame count and resource pointer.

## Functions

None.

---

## Related

- Uses: [resident_event_handler](Include--Common--resident_event_handler), [runtime_declarations](Include--Common--runtime_declarations), [sharedplayer](Include--Common--sharedplayer), [Include/Common/stream](Include--Common--stream), [types](Include--types)
- Used By: [object_instance_transform_and_render_views](Include--Common--object_instance_transform_and_render_views), [track_spline](Include--Common--track_spline), [polytrak2_decodescalarsamples_data](Include--System--polytrak2_decodescalarsamples_data), [compressed_motion](Source--Engine--Anim--compressed_motion)
- Related Blobs: none
