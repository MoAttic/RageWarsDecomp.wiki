<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--virtual_pager) | [Up](Home) | [Next](Include--Common--weapon_unlock_presets)

# weapon_marker_and_profile_views

Source: `Include/Common/weapon_marker_and_profile_views.h`

## Data

### struct WeaponMarkerActorContext

```c
struct WeaponMarkerActorContext
```

A weapon actor as the per frame weapon update sees it.

Behavior:

- The update MUST reach the owner through the actor link.

### struct ObjectWeaponsNextAvailableWeapon

```c
struct ObjectWeaponsNextAvailableWeapon
```

A player as the replacement weapon search sees it.

Behavior:

- The search MUST compare the second byte of each action entry.

### struct WeaponAnimationState

```c
struct WeaponAnimationState
```

A player controller as the barrel spin updates see it.

Behavior:

- Spin updates MUST set the feedback rate.

### struct MarkerNode

```c
struct MarkerNode
```

A player as the red marker drawing sees it through the actor link.

Behavior:

- Drawing MUST only happen while the overlay state is nonzero.

### struct MarkerActor

```c
struct MarkerActor
```

An actor as the red marker drawing receives it.

Behavior:

- Its link MUST name the player that carries the marker.

## Functions

None.

---

## Related

- Uses: [aiprofile](Include--Common--aiprofile), [gameplay_camera](Include--Common--gameplay_camera), [level_actor](Include--Common--level_actor), [resident_event_handler](Include--Common--resident_event_handler), [runtime_declarations](Include--Common--runtime_declarations), [sharedplayer](Include--Common--sharedplayer), [vector4f](Include--Common--vector4f), [types](Include--types)
- Used By: [weapon_initializechargeandstartupcues_data](Include--Render--weapon_initializechargeandstartupcues_data), [weapon_switch_actions](Include--Weapons--weapon_switch_actions), [camera](Source--Camera--camera), [gsky](Source--Camera--gsky), [sky](Source--Camera--sky), [Source/Engine/Cache/cache](Source--Engine--Cache--cache), [map](Source--Engine--map), [menu_image](Source--Frontend--menu_image), [Source/Menu/pak](Source--Menu--pak), [track](Source--Menu--track), [linked](Source--Ui--Tsmos--Smp--linked), [fx](Source--fx), [onscrn](Source--onscrn)
- Related Blobs: none
