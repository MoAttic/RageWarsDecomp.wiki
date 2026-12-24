<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Engine--Instance--insthdr_layouts) | [Up](Home) | [Next](Include--Engine--Unicol--instcol_layouts)

# statinst

Source: `Include/Engine/Instance/Statinst/statinst.h`

## Data

### struct OwnerStaticInstanceDrawGeometryVariant

```c
struct OwnerStaticInstanceDrawGeometryVariant
```

View of a static instance used to draw a geometry variant.

Behavior:

- Exposes the resource descriptor, the transform, the lit resource key flags and the color frame at their offsets.

### struct ResourceBinding

```c
struct ResourceBinding
```

Shared layout of the static instances that bind a resource.

Behavior:

- Exposes the variant, the resource descriptor, the transform, the loaded resource, the runtime lighting state, the registration flags, the status flags and the color frame.

### struct ResourceFadeDefinition

```c
struct ResourceFadeDefinition
```

Definition fields that select a near or far variant.

Behavior:

- Exposes the near value, the far value and the frame threshold that chooses between them.

## Functions

None.

---

## Related

- Uses: [approachlocation](Include--Common--approachlocation), [gameplay_camera](Include--Common--gameplay_camera), [objb](Include--Common--objb), [propgeometry](Include--Common--propgeometry), [runtime_declarations](Include--Common--runtime_declarations), [sharedplayer](Include--Common--sharedplayer), [scene_resource_preview_and_collision_views](Include--Menu--scene_resource_preview_and_collision_views), [material_color_and_fog_views](Include--Render--material_color_and_fog_views), [engine_data_source](Include--System--engine_data_source), [types](Include--types), [geometry](Source--Engine--geometry), [link](Source--Engine--link), [Source/Engine/session](Source--Engine--session)
- Used By: [Source/Engine/Instance/statinst](Source--Engine--Instance--statinst), [Source/Engine/scene](Source--Engine--scene)
- Related Blobs: none
