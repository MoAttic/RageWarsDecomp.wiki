<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Camera--camera_layouts) | [Up](Home) | [Next](Include--Camera--fade_and_color_blend_views)

# collision_sweep_views

Source: `Include/Camera/collision_sweep_views.h`

## Data

### struct UnicolMotionSettings

```c
struct UnicolMotionSettings
```

How an actor's motion reacts to the ground and to other actors.

Behavior:

- A moving actor collides with the ground and with instances as these flags and behaviors say.

### struct Group

```c
struct Group
```

A group of actors with a lead and its members.

Behavior:

- A collision sweep walks the members of a group starting from its lead.

### struct VectorPair

```c
struct VectorPair
```

Two vectors, the start and the end of a sweep.

Behavior:

- A collision sweep moves a point from the first vector to the second.

### struct CollisionSweepWork

```c
struct CollisionSweepWork
```

Scratch space of one collision sweep.

Behavior:

- A collision sweep keeps its working data here while it runs.

## Functions

None.

---

## Related

- Uses: [group](Include--Common--group), [legacy_collision_actor](Include--Common--legacy_collision_actor), [motion_step](Include--Common--motion_step), [sharedplayer](Include--Common--sharedplayer), [types](Include--types)
- Used By: [sequence](Source--Engine--Cinema--sequence), [gobjinst](Source--Engine--Instance--gobjinst), [unicol](Source--Engine--Unicol--unicol)
- Related Blobs: none
