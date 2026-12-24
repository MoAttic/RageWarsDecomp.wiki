<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Render--particle_spawninterpolatedtrail) | [Up](Home) | [Next](Include--Render--rangenode)

# player_controller_reset_views

Source: `Include/Render/player_controller_reset_views.h`

## Data

### struct Cursor

```c
struct Cursor
```

Animation cursor.

Behavior:

- Animation code reads the state, clip, frame and previous frame of the cursor from this record.

### struct CompactAnimationState

```c
struct CompactAnimationState
```

An actor definition header being reset to its defaults.

Behavior:

- Initialization zeroes the kind, character and first selector, opens the gate and sets the send selector to -1.

### struct AnimationSprite

```c
struct AnimationSprite
```

Sprite driven by an animation.

Behavior:

- Animation code reads the model, matrices, scale, pitch, yaw, position and active flag from this record, which lies over a player's HUD effect block.

## Functions

None.

---

## Related

- Uses: [actor_definition](Include--Common--actor_definition), [mtx](Include--Common--mtx), [route_cursor](Include--Common--route_cursor), [sharedplayer](Include--Common--sharedplayer), [small_records](Include--Common--small_records), [vector4f](Include--Common--vector4f), [types](Include--types), [particle](Source--Engine--particle), [Source/Engine/scene](Source--Engine--scene)
- Used By: [playerai_playerai](Include--Ai--Playerai--playerai_playerai), [gobjinst](Source--Engine--Instance--gobjinst)
- Related Blobs: none
