<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--runtime_declarations) | [Up](Home) | [Next](Include--Common--selectionscreenstate)

# scene_switch

Source: `Include/Common/scene_switch.h`

## Data

### struct Bounds2D37

```c
struct Bounds2D37
```

No docblock yet.

Behavior:

- Axis aligned 2D rectangle that stores minimum and maximum X and Z bounds.

### struct SceneModelIdTable

```c
struct SceneModelIdTable
```

Table of 16-bit model ids of a level.

Behavior:

- A scene switch picks a model from it by index.

### struct SceneSwitchDescriptor

```c
struct SceneSwitchDescriptor
```

Descriptor of a scene change object.

Behavior:

- Scene_FindTrackedActors reads it to enable or disable the switch objects of a stage.

### struct SceneStreamPair

```c
struct SceneStreamPair
```

No docblock yet.

Behavior:

- Pair of float values that holds a first and a second streamed scene coordinate, such as the camera volume maximum Y and Z.

## Functions

None.

---

## Related

- Uses: [model_instance](Include--Common--model_instance), [resident_event_handler](Include--Common--resident_event_handler), [runtime_declarations](Include--Common--runtime_declarations), [sharedplayer](Include--Common--sharedplayer), [vector4f](Include--Common--vector4f), [types](Include--types)
- Used By: [world](Include--Common--world), [scene_updateanddrawworld](Include--Scene--scene_updateanddrawworld), [Source/Engine/scene](Source--Engine--scene)
- Related Blobs: none
