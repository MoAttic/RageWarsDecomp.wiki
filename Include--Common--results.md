<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--response) | [Up](Home) | [Next](Include--Common--results_text)

# results

Source: `Include/Common/results.h`

## Data

### struct SceneEffect

```c
struct SceneEffect
```

No docblock yet.

Behavior:

- Pool entry that wraps a full level actor with previous and next list links and a counted owner reference.

### struct CAnimPool

```c
struct CAnimPool
```

No docblock yet.

Behavior:

- Pool of 32 SceneEffect actors with an intrusive free list and used list, as shared by the effect pool consumers.

### struct ResidentDataChunk

```c
struct ResidentDataChunk
```

No docblock yet.

Behavior:

- Resident resource chunk that begins with a width word and a count word and is followed by the byte payload.

## Functions

None.

---

## Related

- Uses: [aiprofile](Include--Common--aiprofile), [effect_slot_pool](Include--Common--effect_slot_pool), [level_actor](Include--Common--level_actor), [sharedplayer](Include--Common--sharedplayer), [types](Include--types)
- Used By: [navigation_actor_search_views](Include--Common--navigation_actor_search_views), [runtime_declarations](Include--Common--runtime_declarations), [world](Include--Common--world), [rangenode](Include--Render--rangenode), [Source/Ai/Devices/movingai](Source--Ai--Devices--movingai), [spawnai](Source--Ai--Devices--spawnai), [Source/Engine/session](Source--Engine--session), [ovlgame](Source--ovlgame)
- Related Blobs: none
