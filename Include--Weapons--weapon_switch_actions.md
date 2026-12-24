<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Weapons--player_inventory) | [Up](Home) | [Next](Include--World--actor_motion_event)

# weapon_switch_actions

Source: `Include/Weapons/weapon_switch_actions.h`

## Data

### struct SourceWeaponApplyScaledSideYaw

```c
struct SourceWeaponApplyScaledSideYaw
```

Source field of the side yaw.

Behavior:

- The side yaw reads the source speed through this layout.

### struct Event

```c
struct Event
```

Side yaw event.

Behavior:

- The side yaw reads the event's side and its source through this layout.

## Functions

None.

---

## Related

- Uses: [approachlocation](Include--Common--approachlocation), [lens_flare](Include--Common--lens_flare), [menu_ui_providers](Include--Common--menu_ui_providers), [shared_debugfield](Include--Common--shared_debugfield), [sharedplayer](Include--Common--sharedplayer), [weapon_marker_and_profile_views](Include--Common--weapon_marker_and_profile_views), [types](Include--types), [pakinterfacescreen](Source--Ui--Tsmos--Screens--pakinterfacescreen)
- Used By: [Source/Ai/player](Source--Ai--player), [playerai](Source--Ai--playerai), [Source/Engine/session](Source--Engine--session)
- Related Blobs: none
