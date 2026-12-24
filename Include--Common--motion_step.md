<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--model_tree_region_operations) | [Up](Home) | [Next](Include--Common--mtx)

# motion_step

Source: `Include/Common/motion_step.h`

## Data

### struct MotionContactResult

```c
struct MotionContactResult
```

No docblock yet.

Behavior:

- Contact result that begins at ActorMotion.collisionState, also passed by the collision resolver to the contact flag helpers.

### struct ActorMotion

```c
struct ActorMotion
```

No docblock yet.

Behavior:

- Movement solver state of one actor, with its sweep extents, start and end points, velocity, contacts, bounds and interpolated position.

## Functions

None.

---

## Related

- Uses: [ccollisioninfo2_t](Include--Common--ccollisioninfo2_t), [sharedplayer](Include--Common--sharedplayer), [types](Include--types)
- Used By: [collision_sweep_views](Include--Camera--collision_sweep_views), [polycol_tracegeometry](Include--Engine--Unicol--Polycol--polycol_tracegeometry)
- Related Blobs: none
