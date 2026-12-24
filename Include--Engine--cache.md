<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Data--WeaponCallbacks--weapon_fire_state_table) | [Up](Home) | [Next](Include--Engine--debug_value_labels)

# cache

Source: `Include/Engine/cache.h`

## Data

### struct HashNode

```c
struct HashNode
```

One entry of the resource hash table: a chained bucket node.

Behavior:

- Holds a lookup key and its value pointer, with a next link that chains colliding keys in the same bucket.

## Functions

None.

---

## Related

- Uses: [cache_allocresourceblock](Include--Cache--cache_allocresourceblock), [types](Include--types)
- Used By: [compressed_motion](Source--Engine--Anim--compressed_motion), [Source/Engine/Cache/cache](Source--Engine--Cache--cache), [Source/Engine/Instance/statinst](Source--Engine--Instance--statinst), [geometry](Source--Engine--geometry), [Source/Engine/scene](Source--Engine--scene)
- Related Blobs: none
