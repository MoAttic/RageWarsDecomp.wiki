<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--geometry_blend_and_instance_views) | [Up](Home) | [Next](Include--Common--heap_arena)

# group

Source: `Include/Common/group.h`

## Data

### struct GameState

```c
struct GameState
```

The busy and paused flags of the game state block.

Behavior:

- The cinema MUST NOT advance while either flag is set.

## Functions

None.

---

## Related

- Uses: [runtime_declarations](Include--Common--runtime_declarations), [sharedplayer](Include--Common--sharedplayer), [types](Include--types)
- Used By: [collision_sweep_views](Include--Camera--collision_sweep_views), [navigation_actor_search_views](Include--Common--navigation_actor_search_views), [runtime_declarations](Include--Common--runtime_declarations)
- Related Blobs: none
