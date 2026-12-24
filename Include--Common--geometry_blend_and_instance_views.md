<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--gameplay_transition) | [Up](Home) | [Next](Include--Common--group)

# geometry_blend_and_instance_views

Source: `Include/Common/geometry_blend_and_instance_views.h`

## Data

### struct Mesh

```c
struct Mesh
```

Display list mesh segment linked into a material group.

Behavior:

- Draws one list with its matrix, auxiliary data and texture scales.

### struct Material18

```c
struct Material18
```

Material record of a model group.

Behavior:

- Drawing reads the flag word and the alpha byte when it blends the group.

### struct Group18

```c
struct Group18
```

Model geometry group with a render mode, its material, its meshes and its links.

Behavior:

- The material group list draws each group in list order.

### struct GeometryModelInstanceEntry

```c
struct GeometryModelInstanceEntry
```

Queued model instance waiting in a material group.

Behavior:

- Carries the display list data and parameters of one instance until the batch is drawn.

### struct ResourceSource

```c
struct ResourceSource
```

Material read while model instances are grouped.

Behavior:

- Supplies the group key and the texture scales of each queued instance.

### struct NodeGeometryGroupModelInstances

```c
struct NodeGeometryGroupModelInstances
```

Tree node keyed by material that holds the list of queued model instances.

Behavior:

- Groups instances of one material so they draw with one state setup.

## Functions

None.

---

## Related

- Uses: [runtime_declarations](Include--Common--runtime_declarations), [types](Include--types)
- Used By: [navigation_actor_search_views](Include--Common--navigation_actor_search_views), [runtime_declarations](Include--Common--runtime_declarations), [rangenode](Include--Render--rangenode), [geometry](Source--Engine--geometry)
- Related Blobs: none
