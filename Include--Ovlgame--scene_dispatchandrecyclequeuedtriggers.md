<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Ovlgame--render_buffer_resources) | [Up](Home) | [Next](Include--Pakinterfacescreen--ovl1_j)

# scene_dispatchandrecyclequeuedtriggers

Source: `Include/Ovlgame/scene_dispatchandrecyclequeuedtriggers.h`

## Data

### struct Level

```c
struct Level
```

No docblock yet.

### struct SceneFrameItemBank

```c
struct SceneFrameItemBank
```

No docblock yet.

### struct Ent

```c
struct Ent
```

No docblock yet.

### struct ParticleEffectRelocationFrame

```c
struct ParticleEffectRelocationFrame
```

No docblock yet.

### struct PieceGroup

```c
struct PieceGroup
```

No docblock yet.

### struct SceneTriggerQueueOwner

```c
struct SceneTriggerQueueOwner
```

No docblock yet.

## Functions

### Scene_DispatchAndRecycleQueuedTriggers

```c
void Scene_DispatchAndRecycleQueuedTriggers(struct SceneTriggerQueueOwner *owner);
```

Release every active entry of owner and move it onto the spare list.

---

## Related

- Uses: [Include/Common/level](Include--Common--level), [note_state](Include--Common--note_state), [runtime_declarations](Include--Common--runtime_declarations), [trigger_and_float_value_operations](Include--Common--trigger_and_float_value_operations), [types](Include--types)
- Used By: [Source/Engine/scene](Source--Engine--scene), [Source/Ovlgame/scene](Source--Ovlgame--scene)
- Related Blobs: none
