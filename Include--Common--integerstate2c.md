<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--hud_effects) | [Up](Home) | [Next](Include--Common--label)

# integerstate2c

Source: `Include/Common/integerstate2c.h`

## Data

### struct Shared_Arg0

```c
struct Shared_Arg0
```

The navigation graph as object linking sees it.

Behavior:

- Linking MUST visit every search node of the graph.

### struct NavigationRawByteStorage

```c
struct NavigationRawByteStorage
```

A byte window onto loaded navigation data.

Behavior:

- Indexing MUST stay inside the loaded data.

### struct Shared_WeaponSlot

```c
struct Shared_WeaponSlot
```

A level actor as object linking sees it.

Behavior:

- Linking MUST match the actor type or model against the point.

### struct AiCharacterDefinition

```c
struct AiCharacterDefinition
```

A character definition as the computer player reads it.

Behavior:

- Difficulty scaling MUST start from these character values.

### struct AiConfig

```c
struct AiConfig
```

Timing settings of one computer player action.

Behavior:

- Each roll MUST add a spread share to its base.

## Functions

None.

---

## Related

- Uses: [actor_definition](Include--Common--actor_definition), [ai_behaviour_types](Include--Common--ai_behaviour_types), [aiprofile](Include--Common--aiprofile), [navigation_graph](Include--Common--navigation_graph), [sharedplayer](Include--Common--sharedplayer), [types](Include--types)
- Used By: [Source/Ai/Nav/player](Source--Ai--Nav--player), [playerai](Source--Ai--playerai)
- Related Blobs: none
