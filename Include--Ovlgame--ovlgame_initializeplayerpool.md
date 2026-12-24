<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Ovlgame--ovlgame_initializedynamiclightpool) | [Up](Home) | [Next](Include--Ovlgame--player_layouts)

# ovlgame_initializeplayerpool

Source: `Include/Ovlgame/ovlgame_initializeplayerpool.h`

## Data

### struct PlayerSpawnActivationActor

```c
struct PlayerSpawnActivationActor
```

Player being activated at a spawn point.

Behavior:

- Activation MUST mark the profile before the round reset.

### struct MenuPlayerPoolRecord

```c
struct MenuPlayerPoolRecord
```

Menu player pool of 0x44 bytes.

Behavior:

- A reset MUST empty both lists and clear every counter.

## Functions

None.

---

## Related

- Uses: [aiprofile](Include--Common--aiprofile), [types](Include--types)
- Used By: [gameplay_transition](Include--Common--gameplay_transition), [player_pool_and_inode_cache_views](Include--Common--player_pool_and_inode_cache_views), [Source/Engine/scene](Source--Engine--scene), [Source/Engine/session](Source--Engine--session), [Source/Ovlgame/scene](Source--Ovlgame--scene)
- Related Blobs: none
