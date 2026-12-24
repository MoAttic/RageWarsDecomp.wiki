<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--gameplay_sound_table) | [Up](Home) | [Next](Include--Common--geometry_blend_and_instance_views)

# gameplay_transition

Source: `Include/Common/gameplay_transition.h`

## Data

### struct Shared_GlobalPlayers

```c
struct Shared_GlobalPlayers
```

The header of the global player list.

Behavior:

- Global player list header holding the player array pointer, the player count, controller bytes and the effects byte.

### struct Shared_PickupAmmoDefinition

```c
struct Shared_PickupAmmoDefinition
```

One ammo pickup.

Behavior:

- Ammo pickup definition holding a lookup id, the label slot naming the item, a message id, three ammo drop amounts and the apply entry.

### struct Shared_HeightBonuses

```c
struct Shared_HeightBonuses
```

The height bonuses of a spawn.

Behavior:

- Height bonus pair holding the spawn height and the projectile height.

## Functions

None.

---

## Related

- Uses: [aiprofile](Include--Common--aiprofile), [gameplay_settings](Include--Common--gameplay_settings), [hud_effects](Include--Common--hud_effects), [level_actor](Include--Common--level_actor), [pickup_entry_tables](Include--Common--pickup_entry_tables), [sharedplayer](Include--Common--sharedplayer), [ovlgame_initializeplayerpool](Include--Ovlgame--ovlgame_initializeplayerpool), [types](Include--types), [onscrn](Source--onscrn)
- Used By: [pickup_definitions](Include--Pickup--pickup_definitions), [weapon_initializechargeandstartupcues_data](Include--Render--weapon_initializechargeandstartupcues_data), [common](Source--Data--common), [Source/Ovlgame/player](Source--Ovlgame--player)
- Related Blobs: none
