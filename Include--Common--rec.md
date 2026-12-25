<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--propgeometry) | [Up](Home) | [Next](Include--Common--record)

# rec

Source: `Include/Common/rec.h`

## Data

### struct TriggeredPathActorPositionWords

```c
struct TriggeredPathActorPositionWords
```

No docblock yet.

Behavior:

- Reads the same position word of a triggered path actor either as a leading byte or as a float coordinate.

### struct WaypointFlags

```c
struct WaypointFlags
```

No docblock yet.

Behavior:

- Reads the flag value of a path waypoint either as a halfword or as a full word.

### struct InteractionModeInfo

```c
struct InteractionModeInfo
```

Entry of an AI mode.

Behavior:

- The entry and update callbacks and the collision settings MUST describe the mode.

### struct CPlatformIntelligence

```c
struct CPlatformIntelligence
```

Platform intelligence settings, the type settings of a platform or door definition.

Behavior:

- Motion, events and sounds of a moving device MUST be read from these settings.

### struct ActorMotionResource

```c
struct ActorMotionResource
```

Intelligence record of a moving device.

Behavior:

- The platform settings MUST follow the common intelligence head.

### struct ActorMotionState

```c
struct ActorMotionState
```

AI state of a moving device: the actor AI state followed by the device words.

Behavior:

- Setup MUST clear the device words before the first update.

### struct WeaponFireState

```c
struct WeaponFireState
```

AI state of a weapon actor: the common actor AI state followed by the weapon words.

Behavior:

- Weapon modes, timers and handlers MUST live in ai; a weapon switch MUST reset the weapon words.

Invariants:

- pad140 holds a word no weapon code reads.

## Functions

None.

---

## Related

- Uses: [actorresourceheader](Include--Common--actorresourceheader), [runtime_declarations](Include--Common--runtime_declarations), [sharedplayer](Include--Common--sharedplayer), [vector4f](Include--Common--vector4f), [types](Include--types)
- Used By: [actionai_layouts](Include--Ai--Devices--actionai_layouts), [movingai_layouts](Include--Ai--Devices--movingai_layouts), [cbarrel_layouts](Include--Ai--cbarrel_layouts), [animationtriggerdefinition](Include--Common--animationtriggerdefinition), [navigation_node_and_route_views](Include--Common--navigation_node_and_route_views), [gobjinst_layouts](Include--Engine--Instance--gobjinst_layouts), [Include/Render/movingai](Include--Render--movingai), [actionhit](Source--Ai--Devices--actionhit), [damageai](Source--Ai--Devices--damageai), [Source/Ai/Devices/movingai](Source--Ai--Devices--movingai), [turretai](Source--Ai--Enemies--turretai), [Source/Ai/weapon](Source--Ai--weapon), [weaponai](Source--Ai--weaponai), [trigger_links](Source--Engine--trigger_links)
- Related Blobs: none
