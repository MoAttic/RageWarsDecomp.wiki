<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Pickup--pickup_applyspecialpickup_symbols) | [Up](Home) | [Next](Include--Pickup--pickup_trailing_text)

# pickup_definitions

Source: `Include/Pickup/pickup_definitions.h`

## Data

### struct PickupIds

```c
struct PickupIds
```

Identity of a power up or weapon pickup.

Behavior:

- Collection MUST use the item id to select the record.

### struct PickupShortIds

```c
struct PickupShortIds
```

Identity of a health or special pickup.

Behavior:

- Collection MUST use the item id to select the record.

### struct PickupPowerupDefinition

```c
struct PickupPowerupDefinition
```

A power up pickup: screen text, identity, flags and handler.

Behavior:

- Collecting it MUST run the handler.

### struct PickupWeaponDefinition

```c
struct PickupWeaponDefinition
```

A weapon pickup: screen text, identity and handler.

Behavior:

- Collecting it MUST run the handler.

### struct PickupHealthDefinition

```c
struct PickupHealthDefinition
```

A health pickup: screen text, identity, values and handler.

Behavior:

- Collecting it MUST run the handler.

### struct PickupSpecialDefinition

```c
struct PickupSpecialDefinition
```

A special pickup: screen text, identity and handler.

Behavior:

- Collecting it MUST run the handler.

## Functions

None.

---

## Related

- Uses: [Include/Ai/Weapon/weapon](Include--Ai--Weapon--weapon), [gameplay_transition](Include--Common--gameplay_transition), [types](Include--types)
- Used By: [pickup](Source--pickup)
- Related Blobs: none
