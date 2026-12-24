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

Initializes the scene effect pool of a camera with all four entries free.

Behavior:

- Empties activeObjects and freeObjects, appends the four entries to freeObjects and clears effectMask.

Parameters:

- `pool`: Scene effect storage to initialize. MUST be valid.

---

## Related

- Uses: [scene_resource_preview_and_collision_views](Include--Menu--scene_resource_preview_and_collision_views)
- Used By: none
- Related Blobs: none
