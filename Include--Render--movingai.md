<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Render--material_color_and_fog_views) | [Up](Home) | [Next](Include--Render--particle_spawninterpolatedtrail)

# movingai

Source: `Include/Render/movingai.h`

## Data

### struct PathMotionInterpolationState

```c
struct PathMotionInterpolationState
```

Interpolation state of a path follower.

Behavior:

- Path motion reads and writes the next position, the path cursor, the angles, the direction blend, the speed and the pause time through this layout.

### struct Rec

```c
struct Rec
```

Record with two pointers.

Behavior:

- Moving actors read two linked pointers through this layout.

### struct PathMotionWaypoint

```c
struct PathMotionWaypoint
```

One waypoint of a path.

Behavior:

- Path motion reads the waypoint's position, heading, flags, arrival radius, blend rate, target speed, angles and pause from this record.

## Functions

None.

---

## Related

- Uses: [rec](Include--Common--rec), [sharedplayer](Include--Common--sharedplayer)
- Used By: [Source/Ai/Devices/movingai](Source--Ai--Devices--movingai)
- Related Blobs: none
