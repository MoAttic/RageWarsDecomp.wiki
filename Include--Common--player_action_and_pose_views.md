<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--pickup_entry_tables) | [Up](Home) | [Next](Include--Common--player_item_inventory)

# player_action_and_pose_views

Source: `Include/Common/player_action_and_pose_views.h`

## Data

### struct PlayerRangedPitchLimits

```c
struct PlayerRangedPitchLimits
```

Pose definition that pitches the body by the player's aim.

Behavior:

- Events outside the first and last index MUST be left unpitched.

### struct Actor126

```c
struct Actor126
```

Player drawn with a force marker.

Behavior:

- The marker offset MAY change only the render flags, hold time and kick yaw of the player.

### struct Object126

```c
struct Object126
```

Actor used as the force marker object.

Behavior:

- The marker MUST move only in the ground plane and turn about the vertical axis.

## Functions

None.

---

## Related

- Uses: [actor_definition](Include--Common--actor_definition), [aiprofile](Include--Common--aiprofile), [level_actor](Include--Common--level_actor), [runtime_declarations](Include--Common--runtime_declarations), [sharedplayer](Include--Common--sharedplayer), [types](Include--types)
- Used By: [Source/Ai/player](Source--Ai--player), [player_updateplayercamera](Source--Ai--player_updateplayercamera), [ai](Source--ai)
- Related Blobs: none
