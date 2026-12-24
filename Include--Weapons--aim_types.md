<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--WeaponStateTables--weapon_state_tables) | [Up](Home) | [Next](Include--Weapons--player_inventory)

# aim_types

Source: `Include/Weapons/aim_types.h`

## Data

### struct AimOutput

```c
struct AimOutput
```

Result of an aim computation.

Behavior:

- An aim result is read as a position, a full quaternion or four words.

### struct AimWeapon

```c
struct AimWeapon
```

Crosshair icons a weapon shows.

Behavior:

- Aiming picks the idle icon without a lock target and the locked icon with one.

## Functions

None.

---

## Related

- Uses: [objb](Include--Common--objb), [sharedplayer](Include--Common--sharedplayer), [vector4f](Include--Common--vector4f), [types](Include--types)
- Used By: [multiplayeroptions](Include--Common--multiplayeroptions), [Source/Ovlgame/scene](Source--Ovlgame--scene)
- Related Blobs: none
