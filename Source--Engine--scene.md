<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Source--Engine--rumble) | [Up](Home) | [Next](Source--Engine--sched)

# scene

Source: `Include/Engine/scene.h`, `Source/Engine/scene.c`

## Data

### struct StridedTable

```c
struct StridedTable
```

No docblock yet.

### struct FloorCell

```c
struct FloorCell
```

No docblock yet.

### struct AnimationPoseFrameSet

```c
struct AnimationPoseFrameSet
```

No docblock yet.

### struct Shared_SceneActorTables

```c
struct Shared_SceneActorTables
```

No docblock yet.

### struct SceneResourceStateView

```c
struct SceneResourceStateView
```

No docblock yet.

### struct SortEntry

```c
struct SortEntry
```

No docblock yet.

### struct RecordSet

```c
struct RecordSet
```

No docblock yet.

### struct SceneVisibilitySettings

```c
struct SceneVisibilitySettings
```

No docblock yet.

### struct ScenePoint

```c
struct ScenePoint
```

No docblock yet.

### struct SceneStaticSection

```c
struct SceneStaticSection
```

No docblock yet.

## Functions

### Scene_UpdateAndDrawWorld

```c
void Scene_UpdateAndDrawWorld(void *world);
```

No docblock yet.

### Scene_UpdateActorsAndRoundState

```c
void Scene_UpdateActorsAndRoundState(Shared_World *world);
```

No docblock yet.

### Scene_DrawTransparentObjects

```c
void Scene_DrawTransparentObjects(Shared_World *world, void *camera);
```

No docblock yet.

### Scene_FindFloorPolygon

```c
s32 Scene_FindFloorPolygon(Shared_World *world, CVector3 *pos);
```

No docblock yet.

### Scene_CollectLevelSwitches

```c
void Scene_CollectLevelSwitches(Shared_World *world);
```

No docblock yet.

### Scene_LoadLevelResources

```c
void Scene_LoadLevelResources(SceneResourceStateView *table, s32 target, s32 allowTransition);
```

No docblock yet.

### Scene_DispatchEnabledEntityTrigger

```c
void Scene_DispatchEnabledEntityTrigger(Shared_World *world, Entity *entity);
```

No docblock yet.

### Engine_TestInstanceBit

```c
static inline s32 Engine_TestInstanceBit(Shared_World *world, ObjB *instance);
```

No docblock yet.

### Scene_BuildPlacedInstances

```c
void Scene_BuildPlacedInstances(Shared_World *world, void ***handle);
```

No docblock yet.

### Scene_UpdateActorVisibility

```c
void Scene_UpdateActorVisibility(Shared_World *world);
```

No docblock yet.

### Scene_RequestVisibleGridSections

```c
void Scene_RequestVisibleGridSections(Shared_World *world);
```

No docblock yet.

### Scene_BuildCachedGeometry

```c
void Scene_BuildCachedGeometry(Shared_World *world);
```

No docblock yet.

### Scene_DrawCachedOpaqueGeometry

```c
void Scene_DrawCachedOpaqueGeometry(Shared_World *scene, void *camera);
```

No docblock yet.

### SceneFindShip

```c
static __inline__ s32 SceneFindShip(SceneModelIdTable *table);
```

No docblock yet.

### Scene_DrawVisibleInstances

```c
void Scene_DrawVisibleInstances(Shared_World *world, GameplayCamera *camera);
```

No docblock yet.

---

## Related

- Uses: [playerai_findtransientplayer](Include--Ai--Player--playerai_findtransientplayer), [animationtriggerdefinition](Include--Common--animationtriggerdefinition), [colorentry](Include--Common--colorentry), [hud_effects](Include--Common--hud_effects), [level_actor](Include--Common--level_actor), [level_goal](Include--Common--level_goal), [objb](Include--Common--objb), [player_join_requests](Include--Common--player_join_requests), [results_text](Include--Common--results_text), [runtime_declarations](Include--Common--runtime_declarations), [scene_switch](Include--Common--scene_switch), [sharedplayer](Include--Common--sharedplayer), [small_records](Include--Common--small_records), [track_spline](Include--Common--track_spline), [world](Include--Common--world), [character_preview](Include--Data--CharacterPreview--character_preview), [Include/Engine/Instance/Statinst/statinst](Include--Engine--Instance--Statinst--statinst), [frontend_address_symbols](Include--Frontend--frontend_address_symbols), [ovlgame_initializeplayerpool](Include--Ovlgame--ovlgame_initializeplayerpool), [scene_dispatchandrecyclequeuedtriggers](Include--Ovlgame--scene_dispatchandrecyclequeuedtriggers), [sceneprimaryactors](Include--Scene--sceneprimaryactors), [simple_instance_record](Include--Scene--simple_instance_record), [engine_data_source](Include--System--engine_data_source), [types](Include--types), [cbarrel](Source--Ai--cbarrel), [defs](Source--Engine--defs), [link](Source--Engine--link), [map](Source--Engine--map), [Source/Engine/session](Source--Engine--session)
- Used By: [level_spawn](Include--Common--level_spawn), [player_controller_reset_views](Include--Render--player_controller_reset_views), [scene_updateanddrawworld](Include--Scene--scene_updateanddrawworld)
- Related Blobs: none
