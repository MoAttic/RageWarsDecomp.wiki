<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--box_contact) | [Up](Home) | [Next](Include--Common--breakable_hits)

# brain

Source: `Include/Common/brain.h`

## Data

### struct NavigationStage

```c
struct NavigationStage
```

One leg of a navigation route: its two nodes and the score computed for it.

Behavior:

- Route splicing MUST read a stage only after it has been scored.

### struct Brain

```c
struct Brain
```

Pointer hazard: Several words hold a different meaning per update; a reader MUST use the member of its own phase.

State of one computer player: route, goals, target, wheel probe, combat timers and ballistic solver.

Behavior:

- Frame, pursuit, combat and aiming updates MUST share this one record per computer player.

## Functions

None.

---

## Related

- Uses: [vector](Include--Common--vector), [types](Include--types)
- Used By: [actorrec](Include--Common--actorrec), [ai_behaviour_types](Include--Common--ai_behaviour_types), [route_chase_records](Include--Common--route_chase_records), [self](Include--Common--self), [weaponselect](Include--Game--weaponselect)
- Related Blobs: none
