<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--obj) | [Up](Home) | [Next](Include--Common--object_instance_transform_and_render_views)

# objb

Source: `Include/Common/objb.h`

## Data

### struct CDLight_t

```c
struct CDLight_t
```

No docblock yet.

Behavior:

- Holds one of the eight 0x18 byte dynamic light pool records, linked into its lists by m_pPrev at +0 and m_pNext at +4.

### struct CROMLevel_t

```c
struct CROMLevel_t
```

No docblock yet.

Behavior:

- Holds the ROM level lighting header with grid distance, directional and ambient light colors, lighting flags and light direction.

### struct Floats

```c
struct Floats
```

No docblock yet.

Behavior:

- Holds a block of six floats addressed by their byte offsets from 0x4 to 0x14.

### struct ItemsHandleOwner

```c
struct ItemsHandleOwner
```

No docblock yet.

Behavior:

- Views the owner of a resource handle and exposes two words at offset 0x11BC.

### struct ObjA

```c
struct ObjA
```

No docblock yet.

Behavior:

- Holds a placed scene object with its state, type, id, position, placement matrices, bounds, render state, timer and distance fade.

### struct ObjB

```c
struct ObjB
```

No docblock yet.

Behavior:

- Holds a placed model object with its room, definition, cached model resource, four matrices, bounds, scale, lighting and cached display list.

### struct CollisionBuildVertex

```c
struct CollisionBuildVertex
```

No docblock yet.

Behavior:

- Holds one collision build vertex with its X, Y and Z coordinates and the ceiling height.

### struct CollisionBuildTriangle

```c
struct CollisionBuildTriangle
```

No docblock yet.

Behavior:

- Holds one collision build triangle with its kind, flags, three vertices, three adjacent triangles and a mask, or the packed region form.

## Functions

None.

---

## Related

- Uses: [level_input](Include--Common--level_input), [packed](Include--Common--packed), [particle_lighting](Include--Common--particle_lighting), [resident_event_handler](Include--Common--resident_event_handler), [sharedplayer](Include--Common--sharedplayer), [vector4f](Include--Common--vector4f), [types](Include--types)
- Used By: [farthest](Include--Ai--Nav--farthest), [navigation_actor_search_views](Include--Common--navigation_actor_search_views), [runtime_declarations](Include--Common--runtime_declarations), [Include/Engine/Instance/Statinst/statinst](Include--Engine--Instance--Statinst--statinst), [polycol_tracegeometry](Include--Engine--Unicol--Polycol--polycol_tracegeometry), [scene_resource_preview_and_collision_views](Include--Menu--scene_resource_preview_and_collision_views), [ovlgame_initializedynamiclightpool](Include--Ovlgame--ovlgame_initializedynamiclightpool), [aim_types](Include--Weapons--aim_types), [insthdr](Source--Engine--Instance--insthdr), [instcol](Source--Engine--Unicol--instcol), [particle](Source--Engine--particle), [Source/Engine/scene](Source--Engine--scene)
- Related Blobs: none
