<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--menuselectionmessage) | [Up](Home) | [Next](Include--Common--model_preview_transform)

# model_instance

Source: `Include/Common/model_instance.h`

## Data

### struct ActorInstanceBody

```c
struct ActorInstanceBody
```

Motion, orientation and resource block of an actor instance, from offset 0x1C to 0xE4.

Behavior:

- Gives the views of an actor record one layout for the data between its definition and its type flag, named after the original debug records of CGameObjectInstance.

### struct ObjectSceneChangeInstanceModel

```c
struct ObjectSceneChangeInstanceModel
```

Actor record read when a scene switches its model.

Behavior:

- Views an actor or weapon instance so that its model number and type flag can change together.

## Functions

None.

---

## Related

- Uses: [vector](Include--Common--vector), [vector4f](Include--Common--vector4f), [types](Include--types)
- Used By: [aiprofile](Include--Common--aiprofile), [scene_switch](Include--Common--scene_switch), [events_layouts](Include--Engine--events_layouts), [material_color_and_fog_views](Include--Render--material_color_and_fog_views)
- Related Blobs: none
