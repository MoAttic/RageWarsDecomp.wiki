<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Audio--voice_and_spatial_source_views) | [Up](Home) | [Next](Include--Camera--camera_layouts)

# cache_allocresourceblock

Source: `Include/Cache/cache_allocresourceblock.h`

## Data

### struct CacheResourceNode

```c
struct CacheResourceNode
```

A cache resource node: its heap allocation, byte size, lock count and state flags.

Behavior:

- The resource cache tracks each resource by its data, size, reference count and flags in this node.

## Functions

None.

---

## Related

- Uses: [types](Include--types)
- Used By: [sharedplayer](Include--Common--sharedplayer), [Include/Engine/cache](Include--Engine--cache)
- Related Blobs: none
