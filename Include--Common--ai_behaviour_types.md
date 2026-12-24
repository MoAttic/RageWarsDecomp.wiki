<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--actorresourceheader) | [Up](Home) | [Next](Include--Common--aiprofile)

# ai_behaviour_types

Source: `Include/Common/ai_behaviour_types.h`

## Data

### struct Behaviour

```c
struct Behaviour
```

No docblock yet.

Behavior:

- Behaviour object of a player. Holds the update callback word at offset 0x8.

### struct PitchProfile

```c
struct PitchProfile
```

No docblock yet.

Behavior:

- Profile view used when computing target pitch. Exposes the scaled flag byte at offset 0x8F.

### struct PitchModel

```c
struct PitchModel
```

No docblock yet.

Behavior:

- Model view used when computing target pitch. Exposes the model height at offset 0x12C.

### struct PitchPlayer

```c
struct PitchPlayer
```

No docblock yet.

Behavior:

- Player view used when computing target pitch. Exposes position, profile and model pointers and the transformed flag.

### struct PitchTarget

```c
struct PitchTarget
```

No docblock yet.

Behavior:

- Target view used when computing target pitch. Exposes the targeted player pointer at offset 0x1D8.

### struct PitchBrain

```c
struct PitchBrain
```

No docblock yet.

Behavior:

- Brain view used when computing target pitch. Holds the player and target pointers, current and previous angle, target position and distance.

### struct AiTarget

```c
struct AiTarget
```

No docblock yet.

Behavior:

- Candidate target seen by an AI controller. Holds the position, a flag word where 0x300000 marks it targetable, and the player pointer.

### struct AiBehaviourEntry

```c
struct AiBehaviourEntry
```

No docblock yet.

Behavior:

- One entry of an AI behaviour table. Holds the behaviour id and its enter and update callback words.

### struct AiBehaviourTable

```c
struct AiBehaviourTable
```

No docblock yet.

Behavior:

- Linked table of AI behaviours. Holds the next table pointer, a default animation and the array of behaviour entries.

### struct AiController

```c
struct AiController
```

No docblock yet.

Behavior:

- State of one computer controlled player. Holds the current behaviour, route and target candidates, wheel ray measurements, aim and speed values, and action timers.

## Functions

None.

---

## Related

- Uses: [aiprofile](Include--Common--aiprofile), [brain](Include--Common--brain), [resident_event_handler](Include--Common--resident_event_handler), [sharedplayer](Include--Common--sharedplayer), [vector4f](Include--Common--vector4f), [rom_callback_word](Include--Data--rom_callback_word), [types](Include--types)
- Used By: [farthest](Include--Ai--Nav--farthest), [integerstate2c](Include--Common--integerstate2c), [route_chase_records](Include--Common--route_chase_records), [attack](Source--Ai--Nav--attack), [behaviour](Source--Ai--Nav--behaviour), [targetfollow](Source--Ai--Nav--targetfollow), [Source/Ai/player](Source--Ai--player), [Source/Ai/weapon](Source--Ai--weapon), [weaponai](Source--Ai--weaponai)
- Related Blobs: none
