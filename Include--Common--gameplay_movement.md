<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--gameplay_camera) | [Up](Home) | [Next](Include--Common--gameplay_reactions)

# gameplay_movement

Source: `Include/Common/gameplay_movement.h`

## Data

### struct Shared_Model

```c
struct Shared_Model
```

The head of a level region as body movement reads it.

Behavior:

- The flags MUST select how movement treats the region.

### struct Shared_StateInfo

```c
struct Shared_StateInfo
```

One movement state of a player: its handlers, flag word and animation.

Behavior:

- Entering a state MUST run its enter handler and then load its sequence flags and animation.

### struct RegionDamageWord

```c
struct RegionDamageWord
```

The death damage and second flag set of a level region, as one word.

Behavior:

- The word test MUST see the second flag set in its low half.

### struct Shared_PickupDef

```c
struct Shared_PickupDef
```

Definition of a placed warp entrance: the intelligence record head and its warp settings.

Behavior:

- A player within the collision radius MUST be moved to the destination.

### struct Shared_Pickup

```c
struct Shared_Pickup
```

A placed warp entrance actor.

Behavior:

- Its definition MUST be read as a warp entrance definition.

### struct Shared_Profile

```c
struct Shared_Profile
```

A player profile as the profile menu reads its quantity.

Behavior:

- The menu MUST show the profile quantity.

## Functions

### strideSound

```c
static inline s32 strideSound(s32 index);
```

Reads the sound value of a word table entry: the low half of the encoded word, sign extended.

Parameters:

- `index`: Entry index in the word table.

Returns: The sound value of the entry.

---

## Related

- Uses: [level_actor](Include--Common--level_actor), [level_placement](Include--Common--level_placement), [shared_scratch](Include--Common--shared_scratch), [sharedplayer](Include--Common--sharedplayer), [types](Include--types)
- Used By: [polycol_tracegeometry](Include--Engine--Unicol--Polycol--polycol_tracegeometry)
- Related Blobs: none
