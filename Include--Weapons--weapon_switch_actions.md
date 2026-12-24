<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Weapons--player_inventory) | [Up](Home) | [Next](Include--World--actor_motion_event)

# weapon_switch_actions

Source: `Include/Weapons/weapon_switch_actions.h`

## Data

### struct SourceWeaponApplyScaledSideYaw

```c
struct SourceWeaponApplyScaledSideYaw
```

The yaw source of a weapon event, seen up to its speed.

Behavior:

- The side yaw MUST be scaled from this speed.

### struct Event

```c
struct Event
```

A side yaw event of a weapon.

Behavior:

- The yaw MUST apply only when the side suits the weapon class.

## Functions

None.

---

## Related

- Uses: [approachlocation](Include--Common--approachlocation), [lens_flare](Include--Common--lens_flare), [menu_ui_providers](Include--Common--menu_ui_providers), [shared_debugfield](Include--Common--shared_debugfield), [sharedplayer](Include--Common--sharedplayer), [weapon_marker_and_profile_views](Include--Common--weapon_marker_and_profile_views), [types](Include--types), [pakinterfacescreen](Source--Ui--Tsmos--Screens--pakinterfacescreen)
- Used By: [Source/Ai/player](Source--Ai--player), [playerai](Source--Ai--playerai), [Source/Engine/session](Source--Engine--session)
- Related Blobs: none
