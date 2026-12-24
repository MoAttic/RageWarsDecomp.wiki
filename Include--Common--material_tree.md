<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--match_settings) | [Up](Home) | [Next](Include--Common--memory_stream_buffer)

# material_tree

Source: `Include/Common/material_tree.h`

## Data

### struct MaterialTreeNode

```c
struct MaterialTreeNode
```

Node of the material search tree keyed by a material key.

Behavior:

- Geometry_FindMaterialNodeOrParent walks the left and right children to find a key.

### struct ModelBoundingBox

```c
struct ModelBoundingBox
```

Axis aligned bounding box of a model.

Behavior:

- Keeps the minimum and maximum corner of the model in model space.

### struct ResourceSectionReference

```c
struct ResourceSectionReference
```

Reference stored in section zero of a resource entry.

Behavior:

- Holds two prefix words ahead of the resource value.

## Functions

None.

---

## Related

- Uses: [sharedplayer](Include--Common--sharedplayer), [vector4f](Include--Common--vector4f), [types](Include--types)
- Used By: [object_instance_transform_and_render_views](Include--Common--object_instance_transform_and_render_views), [graphics_math](Source--Engine--graphics_math)
- Related Blobs: none
