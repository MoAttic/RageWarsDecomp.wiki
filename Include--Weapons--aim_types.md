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

### struct AimActor

```c
struct AimActor
```

Actor fields used for aiming.

Behavior:

- Aiming reads the actor's kind, position, height, flags and focus point through this layout.

### struct AimController

```c
struct AimController
```

Controller field used for aiming.

Behavior:

- Aiming reads whether the controller is active through this layout.

### struct AimWeapon

```c
struct AimWeapon
```

Weapon fields used for aiming.

Behavior:

- Aiming reads the weapon's idle and locked values through this layout.

### struct AimPlayer

```c
struct AimPlayer
```

Player fields used for aiming.

Behavior:

- Aiming reads and writes the player's weapons, ammo, lock state, target and aim vectors through this layout.

## Functions

None.

---

## Related

- Uses: [objb](Include--Common--objb), [sharedplayer](Include--Common--sharedplayer), [vector4f](Include--Common--vector4f), [types](Include--types)
- Used By: [multiplayeroptions](Include--Common--multiplayeroptions), [Source/Ovlgame/scene](Source--Ovlgame--scene)
- Related Blobs: none
