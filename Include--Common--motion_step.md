<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--model_tree_region_operations) | [Up](Home) | [Next](Include--Common--mtx)

# motion_step

Source: `Include/Common/motion_step.h`

## Data

### struct MotionContactResult

```c
struct MotionContactResult
```

Contact words at the start of the contact record of a moving object.

Behavior:

- Contact result that begins at ActorMotion.collisionState, also passed by the collision resolver to the contact flag helpers.

### struct ActorMotion

```c
struct ActorMotion
```

State of one swept movement of an actor.

Behavior:

- Movement solver state of one actor, with its sweep extents, start and end points, velocity, contact record, bounds and interpolated position.

Invariants:

- The words from collisionState to interpolated form one collision polygon record that the segment tests write.

## Functions

None.

---

## Related

- Uses: [box_contact](Include--Common--box_contact), [ccollisioninfo2_t](Include--Common--ccollisioninfo2_t), [sharedplayer](Include--Common--sharedplayer), [types](Include--types)
- Used By: [collision_ray](Include--Anim--collision_ray), [collision_sweep_views](Include--Camera--collision_sweep_views), [output](Include--Common--output), [polycol_tracegeometry](Include--Engine--Unicol--Polycol--polycol_tracegeometry)
- Related Blobs: none
