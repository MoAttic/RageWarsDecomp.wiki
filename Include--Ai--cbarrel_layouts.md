<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Actors--vertex_light_and_actor_views) | [Up](Home) | [Next](Include--Ai--early_movement)

# cbarrel_layouts

Source: `Include/Ai/cbarrel_layouts.h`

## Data

### struct CActor_t

```c
struct CActor_t
```

Actor record fields that the barrel code reads for targeting and event counts.

Behavior:

- The barrel code reads an actor's type, position, object id and event counters through this layout.

### struct SourceBarrelUpdateActorController

```c
struct SourceBarrelUpdateActorController
```

Source actor fields read when an actor controller is updated.

Behavior:

- The controller update reads the source actor's position, kind, height, flags and active word through this layout.

### struct DestBarrelUpdateActorController

```c
struct DestBarrelUpdateActorController
```

Destination actor fields written when an actor controller is updated.

Behavior:

- The controller update stores the destination actor's positions, height, timer and callback through this layout.

## Functions

None.

---

## Related

- Uses: [types](Include--types)
- Used By: [cbarrel](Source--Ai--cbarrel)
- Related Blobs: none
