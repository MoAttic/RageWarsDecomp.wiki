<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Ui--Tsmos--Screens--scenariosetupscreen_layouts) | [Up](Home) | [Next](Include--Weapons--aim_types)

# weapon_state_tables

Source: `Include/WeaponStateTables/weapon_state_tables.h`

## Data

### struct WeaponStateScriptTable

```c
struct WeaponStateScriptTable
```

Each weapon tries its own entries before walking the next table.

Behavior:

- A weapon looks up its fire, alternate fire, ammo and charge states in the tables of this record.

## Functions

None.

---

## Related

- Uses: [weapon_fire_state_table](Include--Data--WeaponCallbacks--weapon_fire_state_table)
- Used By: [rest_source_records](Include--Data--rest_source_records), [Source/Data/Overlays/Weaponslot/constants](Source--Data--Overlays--Weaponslot--constants)
- Related Blobs: none
