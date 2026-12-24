<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--match_settings) | [Up](Home) | [Next](Include--Common--memory_stream_buffer)

# material_tree

Source: `Include/Common/material_tree.h`

## Data

### struct MaterialTreeNode

```c
struct MaterialTreeNode
```

No docblock yet.

Behavior:

- Binary search tree node keyed by a material key, with left and right child pointers.

### struct ModelBoundingBox

```c
struct ModelBoundingBox
```

No docblock yet.

Behavior:

- Axis aligned bounding box of a model given by its minimum and maximum corner vectors.

### struct ResourceSectionReference

```c
struct ResourceSectionReference
```

No docblock yet.

Behavior:

- Reference stored in section zero of a resource entry, holding two prefix words and the resource value.

## Functions

None.

---

## Related

- Uses: [sharedplayer](Include--Common--sharedplayer), [vector4f](Include--Common--vector4f), [types](Include--types)
- Used By: [object_instance_transform_and_render_views](Include--Common--object_instance_transform_and_render_views), [graphics_math](Source--Engine--graphics_math)
- Related Blobs: none
