<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Actors--vertex_light_and_actor_views) | [Up](Home) | [Next](Include--Ai--early_movement)

# cbarrel_layouts

Source: `Include/Ai/cbarrel_layouts.h`

## Data

### struct CActor_t

```c
struct CActor_t
```

A level actor with the counter of live effects laid over it.

Behavior:

- Effect spawning reads the source through actor and counts activeCount down for turret objects.

### struct SourceBarrelUpdateActorController

```c
struct SourceBarrelUpdateActorController
```

The actor whose controller is updated.

Behavior:

- The controller update reads the actor's position, definition kind, yaw, flags and behaviour table.

### struct DestBarrelUpdateActorController

```c
struct DestBarrelUpdateActorController
```

The controller state of an updated actor, with its hit delay and auxiliary words laid over it.

Behavior:

- The controller update stores positions, height and elapsed time in motion and runs its update hook.

## Functions

None.

---

## Related

- Uses: [level_actor](Include--Common--level_actor), [rec](Include--Common--rec), [types](Include--types)
- Used By: [cbarrel](Source--Ai--cbarrel)
- Related Blobs: none
