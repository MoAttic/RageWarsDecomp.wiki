<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--format) | [Up](Home) | [Next](Include--Common--frontend_video_mode)

# frag_tag_scores

Source: `Include/Common/frag_tag_scores.h`

## Data

### struct HudGlobals

```c
struct HudGlobals
```

Heads up display globals at the sprite mode word.

Behavior:

- Player_DrawMatchCountdown reads fade and takes the address of state as its timer record.

### struct PlayerDamageVisualState

```c
struct PlayerDamageVisualState
```

Player damage state and health that drive the damage visuals.

Behavior:

- The visuals read damageState and health.

### struct WorldWeaponsUpdateWorldPlayers

```c
struct WorldWeaponsUpdateWorldPlayers
```

World record words past the player list.

Behavior:

- Player_UpdateWorldPlayers advances spin by 5 degrees each frame and wraps it at 360.

### struct Receiver

```c
struct Receiver
```

Receiving end of a transfer inside a player record.

Behavior:

- The transfer reads index and amount.

### struct CPlayerDamageOverTime_t

```c
struct CPlayerDamageOverTime_t
```

A damage over time effect on a player.

Behavior:

- Damage updates count the frames down and issue the total damage over them.

### struct IntegerStateB4C

```c
struct IntegerStateB4C
```

World record lists of the players that can receive an interaction.

Behavior:

- The registration loop appends to both lists up to 512 and 128 entries.

### struct Game

```c
struct Game
```

State of the running round: the state word and its rules.

Behavior:

- The update loops skip their work in states 8 and 11 and read rules.

### struct MenuWeaponsUpdateWorldPlayers

```c
struct MenuWeaponsUpdateWorldPlayers
```

Match words the player update reads before it opens the frontend.

Behavior:

- A start press opens the frontend unless rules.locked and allowed are both set.

### struct TransientPlayerDamagePacket

```c
struct TransientPlayerDamagePacket
```

A hit on a player: who dealt it and how much.

Behavior:

- Playerai_CreditDamageSource scales amount according to the source.

### struct HudState

```c
struct HudState
```

Countdown timer record that starts at the display state byte.

Behavior:

- Player_DrawMatchCountdown draws while timer is positive.

### struct Player16C0

```c
struct Player16C0
```

Marker matrices of a player record.

Behavior:

- Playerai_DrawAimMarker loads the matrix of the current buffer.

### struct Inventory

```c
struct Inventory
```

Ammo counts inside a player record.

Behavior:

- Callers read the three leading ammo counts.

## Functions

None.

---

## Related

- Uses: [player_updatefragtagselection](Include--Ai--player_updatefragtagselection), [gameplay_camera](Include--Common--gameplay_camera), [multiplayeroptions](Include--Common--multiplayeroptions), [particle_lighting](Include--Common--particle_lighting), [resident_event_handler](Include--Common--resident_event_handler), [sharedplayer](Include--Common--sharedplayer), [vector4f](Include--Common--vector4f), [player_rules](Include--Game--player_rules), [types](Include--types), [mutex](Source--Engine--Cache--mutex)
- Used By: none
- Related Blobs: none
