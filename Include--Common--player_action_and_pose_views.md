<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--pickup_entry_tables) | [Up](Home) | [Next](Include--Common--player_item_inventory)

# player_action_and_pose_views

Source: `Include/Common/player_action_and_pose_views.h`

## Data

### struct EntryPlayerHasLinkedWorldFlagSix

```c
struct EntryPlayerHasLinkedWorldFlagSix
```

No docblock yet.

Behavior:

- Overlays a linked world object to expose the flag halfword at offset 0x52 that Playerai_HasLinkedWorldFlagSix tests.

### struct PlayerRangedPitchLimits

```c
struct PlayerRangedPitchLimits
```

No docblock yet.

Behavior:

- Overlays a pitch limit record to expose its first and last event indices and the pitch divisor.

### struct Actor126

```c
struct Actor126
```

No docblock yet.

Behavior:

- Overlays an actor record to expose its flags, a value at offset 0x1D4, its state halfword at 652 and an offset value at 0x728.

### struct Object126

```c
struct Object126
```

No docblock yet.

Behavior:

- Overlays a positioned object to expose its x and y coordinates and its angle.

## Functions

None.

---

## Related

- Uses: [runtime_declarations](Include--Common--runtime_declarations), [sharedplayer](Include--Common--sharedplayer), [types](Include--types)
- Used By: [Source/Ai/player](Source--Ai--player), [player_updateplayercamera](Source--Ai--player_updateplayercamera), [ai](Source--ai)
- Related Blobs: none
