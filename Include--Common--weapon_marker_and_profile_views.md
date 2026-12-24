<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--virtual_pager) | [Up](Home) | [Next](Include--Common--weapon_unlock_presets)

# weapon_marker_and_profile_views

Source: `Include/Common/weapon_marker_and_profile_views.h`

## Data

### struct WeaponMarkerActorContext

```c
struct WeaponMarkerActorContext
```

No docblock yet.

Behavior:

- Partial view of an actor context exposing a state flag byte and the owner pointer at offset 0x1D8.

### struct ObjectWeaponsNextAvailableWeapon

```c
struct ObjectWeaponsNextAvailableWeapon
```

No docblock yet.

Behavior:

- Partial view of a player weapon inventory with 43 weapon values at offset 0x603 and the selected weapon index.

### struct WeaponAnimationState

```c
struct WeaponAnimationState
```

No docblock yet.

Behavior:

- Partial view of a weapon animation exposing its playback speed at offset 0x168.

### struct MarkerNode

```c
struct MarkerNode
```

No docblock yet.

Behavior:

- Marker node with an active flag, an extra word and matrix sets used to draw weapon markers.

### struct MarkerActor

```c
struct MarkerActor
```

No docblock yet.

Behavior:

- Partial view of an actor exposing its marker node pointer at offset 0x1D8.

## Functions

None.

---

## Related

- Uses: [gameplay_camera](Include--Common--gameplay_camera), [resident_event_handler](Include--Common--resident_event_handler), [runtime_declarations](Include--Common--runtime_declarations), [sharedplayer](Include--Common--sharedplayer), [vector4f](Include--Common--vector4f), [types](Include--types)
- Used By: [weapon_initializechargeandstartupcues_data](Include--Render--weapon_initializechargeandstartupcues_data), [weapon_switch_actions](Include--Weapons--weapon_switch_actions), [camera](Source--Camera--camera), [gsky](Source--Camera--gsky), [sky](Source--Camera--sky), [Source/Engine/Cache/cache](Source--Engine--Cache--cache), [map](Source--Engine--map), [menu_image](Source--Frontend--menu_image), [Source/Menu/pak](Source--Menu--pak), [track](Source--Menu--track), [linked](Source--Ui--Tsmos--Smp--linked), [fx](Source--fx), [onscrn](Source--onscrn)
- Related Blobs: none
