<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Ai--playerai_updatedelayeddamage__player) | [Up](Home) | [Next](Include--Ai--weapon_fire_state_table_row)

# shared_pickupgoalnode

Source: `Include/Ai/shared_pickupgoalnode.h`

## Data

### struct Shared_PickupGoalNode

```c
struct Shared_PickupGoalNode
```

A pickup goal node of the navigation graph.

Behavior:

- Computer players treat the node as a place to run to for a pickup, within its radius.

## Functions

None.

---

## Related

- Uses: [navigation_graph](Include--Common--navigation_graph), [runtime_declarations](Include--Common--runtime_declarations), [types](Include--types)
- Used By: [attacktarget](Source--Ai--Nav--attacktarget), [Source/Ai/Nav/patrol](Source--Ai--Nav--patrol), [nav](Source--Ai--nav), [player_updateplayercamera](Source--Ai--player_updateplayercamera)
- Related Blobs: none
