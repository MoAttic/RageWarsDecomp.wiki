<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--osviscale) | [Up](Home) | [Next](Include--Common--packed)

# output

Source: `Include/Common/output.h`

## Data

### struct Polygon

```c
struct Polygon
```

Collision polygon record of one surface test.

Behavior:

- Holds one candidate polygon with its surface response, up to four vertices and the hit found on it.

Invariants:

- The layout is that of the contact record inside ActorMotion, from collisionState to interpolated.

### struct Ray

```c
struct Ray
```

Ray of a segment against box or rectangle test.

Behavior:

- Gives the box tests the start, end and velocity of a moving actor's sweep and its nearest hit fraction.

### struct CapsuleSweep

```c
struct CapsuleSweep
```

The sweep of a moving actor as the polygon tests see it.

Behavior:

- Holds the sweep extents, settings, end points and the nearest polygon hit found so far.

Invariants:

- The layout is that of ActorMotion up to its contact record, which nearest covers.

### struct Input

```c
struct Input
```

Trace state whose contact the collision result is filled from.

Behavior:

- Gives contact publication the contact record of a finished sweep.

### struct Range

```c
struct Range
```

Sweep extents at the start of a moving actor's sweep.

Behavior:

- The sweep range setup stores the actor's dimensions here.

Invariants:

- The layout is that of the first words of ActorMotion.

### struct CCollisionResults

```c
struct CCollisionResults
```

Results of a collision move.

Behavior:

- Contact publication records the struck actors, contact points, flags and values here.

### struct CollisionSegmentSurface

```c
struct CollisionSegmentSurface
```

A moving actor's sweep as the ground projection sees it.

Behavior:

- The projection moves the sweep end along the ground and damps the actor's velocity.

## Functions

None.

---

## Related

- Uses: [motion_step](Include--Common--motion_step), [runtime_declarations](Include--Common--runtime_declarations), [sharedplayer](Include--Common--sharedplayer), [sky_postscreenmessage](Include--Sched--sky_postscreenmessage), [collision_records](Include--World--collision_records), [types](Include--types)
- Used By: [collision_ray](Include--Anim--collision_ray), [polycol_tracegeometry](Include--Engine--Unicol--Polycol--polycol_tracegeometry), [turretai](Source--Ai--Enemies--turretai), [Source/Ai/Nav/player](Source--Ai--Nav--player), [cbarrel](Source--Ai--cbarrel), [nav](Source--Ai--nav), [Source/Ai/player](Source--Ai--player), [gsky](Source--Camera--gsky), [gobjinst](Source--Engine--Instance--gobjinst), [collide](Source--Engine--Unicol--collide), [instcol](Source--Engine--Unicol--instcol), [events](Source--Engine--events), [track](Source--Menu--track)
- Related Blobs: none
