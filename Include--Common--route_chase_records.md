<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--round_state_variants) | [Up](Home) | [Next](Include--Common--route_cursor)

# route_chase_records

Source: `Include/Common/route_chase_records.h`

## Data

### struct RouteChaseThing

```c
struct RouteChaseThing
```

No docblock yet.

Behavior:

- Chase target record from the legacy US revision C that exposes the world position at offset 0x8.

### struct RouteChaseBot

```c
struct RouteChaseBot
```

No docblock yet.

Behavior:

- Chase bot record that tracks the current route node, goal, destination, target and arrival state at measured offsets.

### struct RouteChasePlayer

```c
struct RouteChasePlayer
```

No docblock yet.

Behavior:

- Chase view of a player that reaches the controlling RouteChaseBot at offset 0x1454.

### struct RouteChaseActor

```c
struct RouteChaseActor
```

No docblock yet.

Behavior:

- Chase view of an actor that reaches its RouteChasePlayer at offset 0x1D8.

## Functions

None.

---

## Related

- Uses: [sharedplayer](Include--Common--sharedplayer), [types](Include--types)
- Used By: [Source/Ai/Nav/patrol](Source--Ai--Nav--patrol), [cbarrel](Source--Ai--cbarrel)
- Related Blobs: none
