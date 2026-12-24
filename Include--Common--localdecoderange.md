<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--loadout) | [Up](Home) | [Next](Include--Common--manager)

# localdecoderange

Source: `Include/Common/localdecoderange.h`

## Data

### struct Anim

```c
struct Anim
```

Playback state of one animation track.

Behavior:

- The resource MUST be resident before the frame fields are sampled.

### struct Pack

```c
struct Pack
```

Header of a packed resource.

Behavior:

- Offsets MUST be measured from the start of the pack.

### struct CGameAnimateState_t

```c
struct CGameAnimateState_t
```

Playback state of a game animation.

Behavior:

- The animation data MUST be resident before it is advanced.

## Functions

None.

---

## Related

- Uses: [resident_event_handler](Include--Common--resident_event_handler), [runtime_declarations](Include--Common--runtime_declarations), [sharedplayer](Include--Common--sharedplayer), [Include/Common/stream](Include--Common--stream), [types](Include--types)
- Used By: [object_instance_transform_and_render_views](Include--Common--object_instance_transform_and_render_views), [track_spline](Include--Common--track_spline), [polytrak2_decodescalarsamples_data](Include--System--polytrak2_decodescalarsamples_data), [compressed_motion](Source--Engine--Anim--compressed_motion)
- Related Blobs: none
