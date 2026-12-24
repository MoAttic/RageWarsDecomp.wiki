<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--round_state_variants) | [Up](Home) | [Next](Include--Common--route_cursor)

# route_chase_records

Source: `Include/Common/route_chase_records.h`

## Data

### struct RouteChaseBot

```c
struct RouteChaseBot
```

The computer player state read by the chase and patrol steps.

Behavior:

- Chase code uses brain for the node, goal, patrol route and arrival words and controller for the destination vector and chased object; both views cover one record.

### struct RouteChaseActor

```c
struct RouteChaseActor
```

A level actor that belongs to a computer player.

Behavior:

- Chase code reaches the player through the actor's controller link and the bot through that player.

## Functions

None.

---

## Related

- Uses: [ai_behaviour_types](Include--Common--ai_behaviour_types), [brain](Include--Common--brain), [level_actor](Include--Common--level_actor), [types](Include--types)
- Used By: [Source/Ai/Nav/patrol](Source--Ai--Nav--patrol), [cbarrel](Source--Ai--cbarrel)
- Related Blobs: none
