<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Frontend--frontend_dispatchplayercountevent) | [Up](Home) | [Next](Include--Frontend--game_options_labels)

# frontend_drawmodelpreview

Source: `Include/Frontend/frontend_drawmodelpreview.h`

## Data

### struct PreviewActorDefinition

```c
struct PreviewActorDefinition
```

The 0x188 byte actor definition a model preview copies in to describe the actor it shows.

Behavior:

- Gives the preview its actor kind, flags, bounds and scale, which the preview's embedded actor is built from.

### struct ModelPreviewActor

```c
struct ModelPreviewActor
```

The 0x2E8 byte level actor a model preview embeds, laid out as LevelActor so the object functions can drive it.

Behavior:

- Stands in for a level actor on the menu screens so a character model can animate and draw there without a level.

### struct ModelPreview

```c
struct ModelPreview
```

A model preview with its actor kind, actor definition copy, embedded actor, position, facing, angle and pitch.

Behavior:

- Shows a spinning character or object model on a menu screen, which callers create, select a model for, move and draw.

## Functions

None.

---

## Related

- Uses: [label](Include--Common--label), [route_cursor](Include--Common--route_cursor)
- Used By: [equip](Source--Frontend--equip), [Source/Frontend/player](Source--Frontend--player), [preview](Source--Frontend--preview), [Source/Frontend/results](Source--Frontend--results), [Source/Menu/character](Source--Menu--character), [character_unlocks](Source--Menu--character_unlocks), [Source/menu](Source--menu)
- Related Blobs: none
