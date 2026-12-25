<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Weapons--aim_types) | [Up](Home) | [Next](Include--Weapons--weapon_switch_actions)

# player_inventory

Source: `Include/Weapons/player_inventory.h`

## Data

None.

## Functions

### Achieve_EnableLevelWeapons

```c
extern void Achieve_EnableLevelWeapons(WeaponPlayer *player);
```

Grants the weapons listed in the level data to a player.

Behavior:

- Only an enabled, unlocked player receives the weapons.

Parameters:

- `player`: Player whose weapon slots are filled.

---

## Related

- Uses: [types](Include--types)
- Used By: [weapon_unlock_presets](Include--Common--weapon_unlock_presets)
- Related Blobs: none
