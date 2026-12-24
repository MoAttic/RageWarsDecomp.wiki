<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Ai--player_updatefragtagselection) | [Up](Home) | [Next](Include--Ai--weapon_fire_state_table_row)

# playerai_updatedelayeddamage__player

Source: `Include/Ai/playerai_updatedelayeddamage__player.h`

## Data

### struct Slot

```c
struct Slot
```

One damage packet slot of twenty four bytes.

Behavior:

- A delayed hit waits in a slot until its timer ends and then lands on the player.

## Functions

None.

---

## Related

- Uses: [small_records](Include--Common--small_records), [types](Include--types)
- Used By: [Source/Ai/player](Source--Ai--player), [player_updateplayercamera](Source--Ai--player_updateplayercamera), [ai](Source--ai)
- Related Blobs: none
