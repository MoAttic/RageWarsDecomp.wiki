<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--widget_tree) | [Up](Home) | [Next](Include--Common--worldsortentry)

# world

Source: `Include/Common/world.h`

## Data

### struct BitReader

```c
struct BitReader
```

No docblock yet.

Behavior:

- Bit stream reader holding a data pointer and the current bit position.

### struct ResourceBitGrid

```c
struct ResourceBitGrid
```

No docblock yet.

Behavior:

- Region grid state of 0x25C bytes filled by Visdata_DecodeRegionGrid. It holds a bit reader, the grid origin, the last cell lookup and one signed code per cell of a 17x17 grid.

### struct WorldTrigger

```c
struct WorldTrigger
```

No docblock yet.

Behavior:

- World trigger record with coordinates, lifetime, flags, kind, state, mode and the visibility group bit index.

### struct SceneResourceSixWordRecord

```c
struct SceneResourceSixWordRecord
```

No docblock yet.

Behavior:

- Scene grid configuration record with an x and z origin, an x and z cell size and column and row counts.

### struct WorldSectorExtent

```c
struct WorldSectorExtent
```

No docblock yet.

Behavior:

- World sector extent holding minimum and maximum x and z bounds and a flag that the streamed cell exists.

### struct WorldSector

```c
struct WorldSector
```

No docblock yet.

Behavior:

- World sector entry with a cache resource node, a pointer to its extent and streamed cell grid coordinates.

### struct SimpleModelHeader

```c
struct SimpleModelHeader
```

No docblock yet.

Behavior:

- Seven words copied from a simple model pack header by Scene_CopySimpleModelHeader.

### struct CActiveLink

```c
struct CActiveLink
```

No docblock yet.

Behavior:

- One trigger timer slot holding the trigger and its remaining lifetime. Scene_QueueTriggerTimer moves it from the world free list to the active list.

### struct Shared_World

```c
struct Shared_World
```

No docblock yet.

Behavior:

- Global world state holding scene resources, actor lists, trigger timers, sectors, particles and lighting. It also tracks level selection, preview and visibility data.

## Functions

None.

---

## Related

- Uses: [effect_slot_pool](Include--Common--effect_slot_pool), [navigation_graph](Include--Common--navigation_graph), [Include/Common/results](Include--Common--results), [scene_switch](Include--Common--scene_switch), [shared_particleinstance](Include--Common--shared_particleinstance), [sharedplayer](Include--Common--sharedplayer), [ovlgame_initializedynamiclightpool](Include--Ovlgame--ovlgame_initializedynamiclightpool), [types](Include--types), [map](Source--Engine--map)
- Used By: [animation_pool](Include--Common--animation_pool), [colorentry](Include--Common--colorentry), [game_session](Include--Common--game_session), [Include/Common/level](Include--Common--level), [polycol_tracegeometry](Include--Engine--Unicol--Polycol--polycol_tracegeometry), [scene_dispatchandrecyclequeuedtriggers](Include--Ovlgame--scene_dispatchandrecyclequeuedtriggers), [scene_updateanddrawworld](Include--Scene--scene_updateanddrawworld), [actionai](Source--Ai--Devices--actionai), [actionhit](Source--Ai--Devices--actionhit), [damageai](Source--Ai--Devices--damageai), [Source/Ai/Devices/movingai](Source--Ai--Devices--movingai), [playermatrix](Source--Ai--Devices--playermatrix), [spawnai](Source--Ai--Devices--spawnai), [turretai](Source--Ai--Enemies--turretai), [instcol](Source--Engine--Unicol--instcol), [link](Source--Engine--link), [Source/Engine/scene](Source--Engine--scene), [Source/Ovlgame/scene](Source--Ovlgame--scene)
- Related Blobs: none
