<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Pickup--pickup_applyspecialpickup_symbols) | [Up](Home) | [Next](Include--Pickup--pickup_trailing_text)

# pickup_definitions

Source: `Include/Pickup/pickup_definitions.h`

## Data

### struct PickupIds

```c
struct PickupIds
```

Identity of a power-up or weapon pickup: the item id, its sound, the weapon slot it feeds and the argument it carries.

Behavior:

- A power up or weapon pickup is identified by its item id, sound, weapon slot and argument.

### struct PickupShortIds

```c
struct PickupShortIds
```

Identity of a health or special pickup.

Behavior:

- A health or special pickup is identified by its item id and sound.

### struct PickupPowerupDefinition

```c
struct PickupPowerupDefinition
```

The `label` of each record is the address of its screen text; `handler` words are the addresses of the functions that apply the pickup (called as handler(actor, record)).

Behavior:

- A power up pickup gives its screen text, identity, flags and the handler that applies it.

### struct PickupWeaponDefinition

```c
struct PickupWeaponDefinition
```

One weapon pickup definition.

Behavior:

- A weapon pickup gives its screen text, identity and the handler that applies it.

### struct PickupHealthDefinition

```c
struct PickupHealthDefinition
```

One health pickup definition.

Behavior:

- A health pickup gives its screen text, identity, values and the handler that applies it.

### struct PickupSpecialDefinition

```c
struct PickupSpecialDefinition
```

One special pickup definition.

Behavior:

- A special pickup gives its screen text, identity and the handler that applies it.

## Functions

None.

---

## Related

- Uses: [Include/Ai/Weapon/weapon](Include--Ai--Weapon--weapon), [gameplay_transition](Include--Common--gameplay_transition), [types](Include--types)
- Used By: [pickup](Source--pickup)
- Related Blobs: none
