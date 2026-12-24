<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Ovlgame--ovlgame_initializedynamiclightpool) | [Up](Home) | [Next](Include--Ovlgame--player_layouts)

# ovlgame_initializeplayerpool

Source: `Include/Ovlgame/ovlgame_initializeplayerpool.h`

## Data

### struct PlayerSpawnActivationActor

```c
struct PlayerSpawnActivationActor
```

Player fields used to activate a spawn.

Behavior:

- Spawn activation reads the part and the two effect blocks of the player through this layout.

### struct MenuPlayerPoolRecord

```c
struct MenuPlayerPoolRecord
```

A 0x44-byte record: three leading words, two lists of 0x16DC/0x16E0-linked nodes, four trailing words.

Behavior:

- The menu player pool keeps its player counts, free and active lists and flags in this record.

## Functions

None.

---

## Related

- Uses: [types](Include--types)
- Used By: [gameplay_transition](Include--Common--gameplay_transition), [player_pool_and_inode_cache_views](Include--Common--player_pool_and_inode_cache_views), [Source/Engine/scene](Source--Engine--scene), [Source/Engine/session](Source--Engine--session), [Source/Ovlgame/scene](Source--Ovlgame--scene)
- Related Blobs: none
