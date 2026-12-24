<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--osviscale) | [Up](Home) | [Next](Include--Common--packed)

# output

Source: `Include/Common/output.h`

## Data

### struct PolygonCCollisionTestRayCylinder

```c
struct PolygonCCollisionTestRayCylinder
```

No docblock yet.

Behavior:

- Views a collision polygon during a ray cylinder test and exposes its type, kind, flag, hit point, normal and ray parameter.

### struct Ray

```c
struct Ray
```

No docblock yet.

Behavior:

- Views a collision ray and exposes its start, end and direction vectors and the nearest hit distance.

### struct Polygon

```c
struct Polygon
```

No docblock yet.

Behavior:

- Holds a collision polygon with its type, response, kind, category, flags, up to four vertices, normal and hit result.

### struct RayCCollisionTestRayCylinder

```c
struct RayCCollisionTestRayCylinder
```

No docblock yet.

Behavior:

- Views a ray for a cylinder test and exposes its start, end, direction, slack and the nearest polygon hit.

### struct CapsuleSweep

```c
struct CapsuleSweep
```

No docblock yet.

Behavior:

- Holds a capsule sweep query with its radii, height, flags, surface, start and end points, slack and the nearest polygon hit.

### struct Instance

```c
struct Instance
```

No docblock yet.

Behavior:

- Views a collision instance and exposes one value word at offset 0x14.

### struct Input

```c
struct Input
```

No docblock yet.

Behavior:

- Views the input record of a collision query and exposes its type, contact values, contact normal, instance pointer and block value.

### struct Range

```c
struct Range
```

No docblock yet.

Behavior:

- Holds a collision range with a low and high bound, a count, an extra value and a limit.

### struct CCollisionResults

```c
struct CCollisionResults
```

No docblock yet.

Behavior:

- Holds the results of a collision test: hit instances, vectors, contact flags, contact values and the particle velocity.

### struct CollisionSegmentSurface

```c
struct CollisionSegmentSurface
```

No docblock yet.

Behavior:

- Views a collision surface used by segment tests and exposes its limits pointer, corner coordinates and height.

## Functions

None.

---

## Related

- Uses: [runtime_declarations](Include--Common--runtime_declarations), [sharedplayer](Include--Common--sharedplayer), [sky_postscreenmessage](Include--Sched--sky_postscreenmessage), [collision_records](Include--World--collision_records), [types](Include--types)
- Used By: [collision_ray](Include--Anim--collision_ray), [polycol_tracegeometry](Include--Engine--Unicol--Polycol--polycol_tracegeometry), [turretai](Source--Ai--Enemies--turretai), [Source/Ai/Nav/player](Source--Ai--Nav--player), [cbarrel](Source--Ai--cbarrel), [nav](Source--Ai--nav), [Source/Ai/player](Source--Ai--player), [gsky](Source--Camera--gsky), [gobjinst](Source--Engine--Instance--gobjinst), [instcol](Source--Engine--Unicol--instcol), [events](Source--Engine--events), [track](Source--Menu--track)
- Related Blobs: none
