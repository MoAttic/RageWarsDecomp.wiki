<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--gameplay_movement) | [Up](Home) | [Next](Include--Common--gameplay_settings)

# gameplay_reactions

Source: `Include/Common/gameplay_reactions.h`

## Data

### struct CDamageInfo_t

```c
struct CDamageInfo_t (typedef CDamageInfo)
```

Damage request handed to a damage hook.

Behavior:

- Damage events fill it and the victim hook reads the target, hits, radius, flags and shield.

### struct Shared_ReactionObjectKind

```c
struct Shared_ReactionObjectKind
```

Leading bytes of a level actor that classify it.

Behavior:

- Damage code reads category (1 player, 2 effect) and the type of the actor.

### struct Shared_ReactionActor

```c
struct Shared_ReactionActor
```

Level actor as seen by damage and reaction code.

Behavior:

- Damage events read its kind, position, heading, height and owner, and store health and flags.

### struct Shared_ReactionPlayer

```c
struct Shared_ReactionPlayer
```

Player record as seen by damage and reaction code.

Behavior:

- Damage and kill handling reads and updates health, timers, kill history and messages.

### struct Shared_ReactionFlags

```c
struct Shared_ReactionFlags
```

Attributes of a level model record.

Behavior:

- Sky effects read height, flags and mask; damage code reads flags52.

## Functions

None.

---

## Related

- Uses: [runtime_declarations](Include--Common--runtime_declarations), [vector](Include--Common--vector), [shared_reactioninteraction](Include--Render--shared_reactioninteraction), [types](Include--types)
- Used By: [playerai_playerai](Include--Ai--Playerai--playerai_playerai), [playerai](Source--Ai--playerai)
- Related Blobs: none
