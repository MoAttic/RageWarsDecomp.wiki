<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--selectionscreenstate) | [Up](Home) | [Next](Include--Common--session_state)

# self

Source: `Include/Common/self.h`

## Data

### struct Self

```c
struct Self
```

A player record as the visible pursuit update receives it.

Behavior:

- The pursuit update MUST treat it as a whole player.

### struct CloseAttackBrain

```c
struct CloseAttackBrain
```

The brain as the close attack pickup search sees it.

Behavior:

- The search MUST set the route phase of the brain.

### struct CloseAttackActor

```c
struct CloseAttackActor
```

A player record as the close attack updates receive it.

Behavior:

- Combat updates MUST treat it as a whole player.

### struct WheelProbeState

```c
struct WheelProbeState
```

The brain as the wheel probe reset sees it.

Behavior:

- A reset MUST refill both wheel tables of a brain that has a player.

### struct WheelProbeClipState

```c
struct WheelProbeClipState
```

The brain as the wheel probe step sees it.

Behavior:

- Each step MUST measure one ray and advance the ray index.

## Functions

None.

---

## Related

- Uses: [aiprofile](Include--Common--aiprofile), [brain](Include--Common--brain), [navigation_node_and_route_views](Include--Common--navigation_node_and_route_views), [sharedplayer](Include--Common--sharedplayer), [types](Include--types)
- Used By: [farthest](Include--Ai--Nav--farthest), [behaviour](Source--Ai--Nav--behaviour), [Source/Ai/Nav/patrol](Source--Ai--Nav--patrol), [reselect](Source--Ai--Nav--reselect), [targetfollow](Source--Ai--Nav--targetfollow), [playerai](Source--Ai--playerai), [RAXPlayer](Source--Engine--Audio--RAXPlayer), [audioworld](Source--Engine--Audio--audioworld), [geometry](Source--Engine--geometry), [lists](Source--Engine--lists), [Source/Frontend/player](Source--Frontend--player), [scenariosetupscreen](Source--Ui--Tsmos--Screens--scenariosetupscreen)
- Related Blobs: none
