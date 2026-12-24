<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--texture_request) | [Up](Home) | [Next](Include--Common--track_spline)

# timing_world

Source: `Include/Common/timing_world.h`

## Data

### struct TimingWorld

```c
struct TimingWorld
```

Frontend timing world with the screen message viewport, elapsed time, mode transitions and fade.

Behavior:

- The frame timing code advances it once per frame.

### struct FrameCallback

```c
struct FrameCallback
```

Frame callback table.

Behavior:

- Holds a draw callback followed by the two other state dispatch slots.

## Functions

None.

---

## Related

- Uses: [gameplay_camera](Include--Common--gameplay_camera), [textlayermetrics](Include--Common--textlayermetrics), [types](Include--types)
- Used By: [Source/Engine/session](Source--Engine--session)
- Related Blobs: none
