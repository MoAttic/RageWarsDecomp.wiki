<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Render--animation_frame_and_ribbon_views) | [Up](Home) | [Next](Include--Render--movingai)

# material_color_and_fog_views

Source: `Include/Render/material_color_and_fog_views.h`

## Data

### struct Material

```c
struct Material
```

Material flags as render code reads them.

Behavior:

- Lets drawing test the node type byte of a material.

### struct Owner104

```c
struct Owner104
```

Actor whose flag word drawing reads.

Behavior:

- Lets the owner filtered passes test the low half of the actor flag word.

### struct SharedModelTintMaterial

```c
struct SharedModelTintMaterial
```

Tint material of a shared model, laid out as a mesh material.

Behavior:

- Menu and effect drawing override the flags, color and fog of the tint.

### struct QueuedModelInstance

```c
struct QueuedModelInstance
```

Model instance waiting to be drawn.

Behavior:

- The renderer reads the matrix, lights, vertices and segmented flag of a queued instance.

## Functions

None.

---

## Related

- Uses: [model_instance](Include--Common--model_instance), [sharedplayer](Include--Common--sharedplayer), [types](Include--types)
- Used By: [runtime_declarations](Include--Common--runtime_declarations), [Source/Achieve/results](Source--Achieve--results), [actionai](Source--Ai--Devices--actionai), [playerai](Source--Ai--playerai), [gobjinst](Source--Engine--Instance--gobjinst), [geometry](Source--Engine--geometry), [Source/Engine/session](Source--Engine--session), [Source/Frontend/menu](Source--Frontend--menu), [Source/Frontend/player](Source--Frontend--player), [Source/Frontend/results](Source--Frontend--results), [Source/Menu/Items/player](Source--Menu--Items--player), [character_unlocks](Source--Menu--character_unlocks), [items](Source--Menu--items), [match_reason](Source--Ui--Tsmos--Screens--match_reason), [pakinterfacescreen](Source--Ui--Tsmos--Screens--pakinterfacescreen), [ai](Source--ai), [Source/frontend](Source--frontend)
- Related Blobs: none
