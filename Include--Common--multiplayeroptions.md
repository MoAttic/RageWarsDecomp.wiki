<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--mtx) | [Up](Home) | [Next](Include--Common--name)

# multiplayeroptions

Source: `Include/Common/multiplayeroptions.h`

## Data

### struct SharedMovement

```c
struct SharedMovement
```

Movement tuning of one movement mode.

Behavior:

- Thrust updates read the acceleration, limit, decay, strafe and boost values and play boostSoundId.

### struct Tuning

```c
struct Tuning
```

Movement tuning read by the climb and swim states.

Behavior:

- Those states play movement.boostSoundId as their stroke sound.

### struct ActorHealthDefinition

```c
struct ActorHealthDefinition
```

Actor definition that carries a health word.

Behavior:

- Health setup reads health when the definition kind has a 32 bit value.

### struct PickupHealthActorDefinition

```c
struct PickupHealthActorDefinition
```

Pickup definition that carries a health half word.

Behavior:

- Health setup reads health when the definition kind has a 16 bit value.

### struct MovementDescriptor

```c
struct MovementDescriptor
```

Character definition as read by movement and pickup setup.

Behavior:

- Movement reads speed; actor setup reads the two levels.

### struct DraftAimWeapon

```c
struct DraftAimWeapon
```

Leading part of a weapon information record.

Behavior:

- Aim assist reads the cone angle of the selected weapon.

### struct HudTickerWords

```c
struct HudTickerWords
```

Words the heads up display keeps in the player record beyond those the record names.

Behavior:

- Player_DrawHeadsUpDisplay advances the icon frames and stores the drawn width of each ticker name here.

## Functions

None.

---

## Related

- Uses: [actor_definition](Include--Common--actor_definition), [aiprofile](Include--Common--aiprofile), [resident_event_handler](Include--Common--resident_event_handler), [sharedplayer](Include--Common--sharedplayer), [vector4f](Include--Common--vector4f), [aim_types](Include--Weapons--aim_types), [types](Include--types), [player_updateplayercamera](Source--Ai--player_updateplayercamera)
- Used By: [frag_tag_scores](Include--Common--frag_tag_scores), [navigation_actor_search_views](Include--Common--navigation_actor_search_views), [runtime_declarations](Include--Common--runtime_declarations)
- Related Blobs: none
