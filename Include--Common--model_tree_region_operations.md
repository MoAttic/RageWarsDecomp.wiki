<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--model_preview_transform) | [Up](Home) | [Next](Include--Common--motion_step)

# model_tree_region_operations

Source: `Include/Common/model_tree_region_operations.h`

## Data

### struct RegionVertexReference

```c
struct RegionVertexReference
```

Region vertex reference read as a plain pointer or as a model tree node pointer.

Behavior:

- Lets the region code use one word for both views.

### struct ModelTreeNode

```c
struct ModelTreeNode
```

Node of a model tree with a model id, flags, three corners and three neighbour branches.

Behavior:

- Lets the gregion walks mark and reshape every connected node that shares a model id.

## Functions

None.

---

## Related

- Uses: [sharedplayer](Include--Common--sharedplayer), [light_volume_lookup](Include--Engine--light_volume_lookup), [types](Include--types)
- Used By: [events](Source--Engine--events), [gregion](Source--Engine--gregion)
- Related Blobs: none
