<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Ovlgame--ovlgame_initializeplayerpool) | [Up](Home) | [Next](Include--Ovlgame--render_buffer_resources)

# player_layouts

Source: `Include/Ovlgame/player_layouts.h`

## Data

### struct RespawnPlayer

```c
struct RespawnPlayer
```

Player fields reset on respawn.

Behavior:

- Respawn MUST restore health and clear timers, effects and the carried object. Unnamed spans belong to fields of struct Player that respawn does not touch.

## Functions

None.

---

## Related

- Uses: [types](Include--types)
- Used By: [Source/Ovlgame/player](Source--Ovlgame--player)
- Related Blobs: none
