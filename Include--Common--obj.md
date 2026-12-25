<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--numberpadscreen) | [Up](Home) | [Next](Include--Common--objb)

# obj

Source: `Include/Common/obj.h`

## Data

### struct TurretSetupState

```c
struct TurretSetupState
```

Runtime state of a turret actor, from the start of its AI state.

Behavior:

- Installation MUST set the handlers, and the sentry turret MUST retire when its count or timer runs out.

### struct CTurretIntelligence_t

```c
struct CTurretIntelligence_t
```

Turret intelligence settings, the turret part of an actor definition.

Behavior:

- Targeting, turning and track movement MUST be read from these settings.

### struct NavigationTrack

```c
struct NavigationTrack
```

An actor definition as turrets and moving devices read it: the intelligence record head and its type settings.

Behavior:

- The type settings MUST follow the common intelligence words.

### struct NavActor

```c
struct NavActor
```

A navigation actor seen as a player, a level actor or an owner record.

Behavior:

- All members MUST describe the same actor.

### struct NavVec

```c
struct NavVec
```

A navigation vector with a fourth word.

Behavior:

- Vector math MUST use only the three components.

### struct RotationObject

```c
struct RotationObject
```

A turret state as its mounting direction is read.

Behavior:

- The direction MUST tilt world up onto the mount.

### struct WeaponEventSource

```c
struct WeaponEventSource
```

No docblock yet.

Behavior:

- Views the shared object layout that weapon event code uses and exposes its event enabled flag at offset 0xCB.

## Functions

None.

---

## Related

- Uses: [actorresourceheader](Include--Common--actorresourceheader), [aiprofile](Include--Common--aiprofile), [level_actor](Include--Common--level_actor), [resident_event_handler](Include--Common--resident_event_handler), [runtime_declarations](Include--Common--runtime_declarations), [sharedplayer](Include--Common--sharedplayer), [vector4f](Include--Common--vector4f), [types](Include--types)
- Used By: [actionai](Source--Ai--Devices--actionai), [camera](Source--Camera--camera), [insthdr](Source--Engine--Instance--insthdr), [PLTFMCOL](Source--Engine--Unicol--PLTFMCOL), [gregion](Source--Engine--gregion)
- Related Blobs: none
