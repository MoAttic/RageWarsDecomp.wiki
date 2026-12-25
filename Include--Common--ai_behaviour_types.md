<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--actorresourceheader) | [Up](Home) | [Next](Include--Common--aiprofile)

# ai_behaviour_types

Source: `Include/Common/ai_behaviour_types.h`

## Data

### struct Behaviour

```c
struct Behaviour
```

Behaviour a computer player is running: the leading words of its behaviour table entry.

Behavior:

- Brain.behaviour points here; the frame update calls update when its address is nonzero.

### struct AiTarget

```c
struct AiTarget
```

Candidate target of a computer player, laid over the record of a player.

Behavior:

- Target selection reads record.pos, tests record.actorParts[0].flags (0x300000 marks a player that may be targeted) and follows record.linkedPlayer to the player record.

### struct AiBehaviourEntry

```c
struct AiBehaviourEntry
```

One entry of an AI behaviour table.

Behavior:

- Scaled_SetBehaviourState selects the entry whose id matches; an id of -1 ends the entry list.

### struct AiBehaviourTable

```c
struct AiBehaviourTable
```

Linked table of AI behaviours or weapon animations.

Behavior:

- Behaviour lookup walks entries and then next; weapon model changes read defaultAnimation.

### struct AiController

```c
struct AiController
```

State of one computer controlled player: route, targets, wheel rays, aim solver and action timers.

Behavior:

- Navigation, targeting and aiming updates share this record; it is the storage that Brain names.

## Functions

None.

---

## Related

- Uses: [aiprofile](Include--Common--aiprofile), [brain](Include--Common--brain), [resident_event_handler](Include--Common--resident_event_handler), [sharedplayer](Include--Common--sharedplayer), [vector4f](Include--Common--vector4f), [rom_callback_word](Include--Data--rom_callback_word), [types](Include--types)
- Used By: [farthest](Include--Ai--Nav--farthest), [integerstate2c](Include--Common--integerstate2c), [route_chase_records](Include--Common--route_chase_records), [attack](Source--Ai--Nav--attack), [behaviour](Source--Ai--Nav--behaviour), [targetfollow](Source--Ai--Nav--targetfollow), [Source/Ai/player](Source--Ai--player), [Source/Ai/weapon](Source--Ai--weapon), [weaponai](Source--Ai--weaponai)
- Related Blobs: none
