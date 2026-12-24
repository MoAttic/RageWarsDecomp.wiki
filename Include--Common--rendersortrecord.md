<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--rendersettings) | [Up](Home) | [Next](Include--Common--resident_event_handler)

# rendersortrecord

Source: `Include/Common/rendersortrecord.h`

## Data

### struct RenderSortRecord

```c
struct RenderSortRecord
```

Sortable render item.

Behavior:

- Represents a sortable render item as an eight byte record of an item index and its depth.

### struct Quad

```c
struct Quad
```

Four cornered collision polygon.

Behavior:

- Describes a four cornered collision surface with its kind, corner positions and surface normal.

Invariants:

- The layout is the start of SurfaceHit.

### struct Plane

```c
struct Plane
```

Collision plane stored as a polygon.

Behavior:

- Describes a collision plane with a position on the plane and its surface normal.

Invariants:

- The layout is the start of SurfaceHit; vertices[0] is a point on the plane.

## Functions

None.

---

## Related

- Uses: [box_contact](Include--Common--box_contact), [resident_event_handler](Include--Common--resident_event_handler), [sharedplayer](Include--Common--sharedplayer), [types](Include--types)
- Used By: [collision_ray](Include--Anim--collision_ray), [approachlocation](Include--Common--approachlocation), [instcol](Source--Engine--Unicol--instcol)
- Related Blobs: none
