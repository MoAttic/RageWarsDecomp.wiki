<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Engine--Audio--channel_layouts) | [Up](Home) | [Next](Include--Engine--Instance--insthdr_layouts)

# gobjinst_layouts

Source: `Include/Engine/Instance/gobjinst_layouts.h`

## Data

### struct Shared_FrameProfile

```c
struct Shared_FrameProfile
```

Timing record of one profiled frame section.

Behavior:

- Totals MUST be rolled over when the frame number changes.

### struct SceneObject

```c
struct SceneObject
```

Actor seen by the cached display list draw.

Behavior:

- The draw callback MUST be set before the actor is drawn.

### struct InteractionActor

```c
struct InteractionActor
```

Actor tested for an interaction.

Behavior:

- The definition MUST NOT be null.

## Functions

None.

---

## Related

- Uses: [actorresourceheader](Include--Common--actorresourceheader), [level_actor](Include--Common--level_actor), [packed](Include--Common--packed), [rec](Include--Common--rec), [sharedplayer](Include--Common--sharedplayer), [types](Include--types)
- Used By: [gobjinst](Source--Engine--Instance--gobjinst)
- Related Blobs: none
