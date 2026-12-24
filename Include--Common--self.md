<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--selectionscreenstate) | [Up](Home) | [Next](Include--Common--session_state)

# self

Source: `Include/Common/self.h`

## Data

### struct Self

```c
struct Self
```

No docblock yet.

Behavior:

- Partial player actor view that exposes position, flags, yaw, slot and strafe, plus the brain pointer used for navigation.

### struct BrainNavUpdateVisiblePursuit

```c
struct BrainNavUpdateVisiblePursuit
```

No docblock yet.

Behavior:

- Partial bot brain view for visible pursuit that holds the route, route nodes, target, clearance values and visibility counters.

### struct CloseAttackActor

```c
struct CloseAttackActor
```

No docblock yet.

Behavior:

- Partial player actor view for close attack logic that exposes position, yaw, slot, strafe, forward, buttons and brain.

### struct CloseAttackBrain

```c
struct CloseAttackBrain
```

No docblock yet.

Behavior:

- Partial bot brain view for close attack logic that holds route data, target, combat state, attack pattern and fire timer.

### struct WheelProbeState

```c
struct WheelProbeState
```

No docblock yet.

Behavior:

- State of the wheel probe that holds an active flag, a timer, two sets of eight probe values, a level and a ready flag.

### struct WheelProbeClipState

```c
struct WheelProbeClipState
```

No docblock yet.

Behavior:

- Clip playback state of the wheel probe that holds the clip pointer and the current frame.

## Functions

None.

---

## Related

- Uses: [navigation_node_and_route_views](Include--Common--navigation_node_and_route_views), [sharedplayer](Include--Common--sharedplayer), [types](Include--types)
- Used By: [farthest](Include--Ai--Nav--farthest), [behaviour](Source--Ai--Nav--behaviour), [Source/Ai/Nav/patrol](Source--Ai--Nav--patrol), [reselect](Source--Ai--Nav--reselect), [targetfollow](Source--Ai--Nav--targetfollow), [playerai](Source--Ai--playerai), [RAXPlayer](Source--Engine--Audio--RAXPlayer), [audioworld](Source--Engine--Audio--audioworld), [geometry](Source--Engine--geometry), [lists](Source--Engine--lists), [Source/Frontend/player](Source--Frontend--player), [scenariosetupscreen](Source--Ui--Tsmos--Screens--scenariosetupscreen)
- Related Blobs: none
