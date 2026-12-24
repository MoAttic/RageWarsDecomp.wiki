<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Source--Menu--Items--player) | [Up](Home) | [Next](Source--Menu--Items--pools)

# pool

Source: `Source/Menu/Items/pool.c`

## Data

None.

## Functions

### Pool_InitEntryPool

```c
void Pool_InitEntryPool(Scene *pool);
```

Prepares the four entry pool of a scene.

Behavior:

- Leaves all four entries on the free list, the active list empty and the effect mask cleared.

Parameters:

- `pool`: scene that owns the entries.

---

## Related

- Uses: [scene_resource_preview_and_collision_views](Include--Menu--scene_resource_preview_and_collision_views)
- Used By: none
- Related Blobs: none
