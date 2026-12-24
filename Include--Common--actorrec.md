<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--actor_header) | [Up](Home) | [Next](Include--Common--actorresourceheader)

# actorrec

Source: `Include/Common/actorrec.h`

## Data

### struct ObjNavComputeScaledPointCentroid

```c
struct ObjNavComputeScaledPointCentroid
```

The brain as the detour centroid step sees it.

Behavior:

- The step MUST average the candidate directions into the aim point.

### struct SelectionNavAppendDirectionalRouteStage

```c
struct SelectionNavAppendDirectionalRouteStage
```

The brain as the detour scoring and splicing steps see it.

Behavior:

- Scoring MUST finish before a leg is spliced into the route.

### struct ActorRec

```c
struct ActorRec
```

The brain as the ballistic pitch solver sees it.

Behavior:

- The solver MUST keep its state here between calls.

### struct ObjNavFindSpecialLinkedCandidate

```c
struct ObjNavFindSpecialLinkedCandidate
```

The brain as the detour node search sees it.

Behavior:

- The search MUST test the four queued nodes in order.

### struct BallisticResourceKeys

```c
struct BallisticResourceKeys
```

The resource key section of the ballistic pack.

Behavior:

- The solver MUST load it by selector 1.

### struct BallisticResourceRecords

```c
struct BallisticResourceRecords
```

The particle record section of the ballistic pack.

Behavior:

- The solver MUST load it by selector 2.

## Functions

None.

---

## Related

- Uses: [aiprofile](Include--Common--aiprofile), [brain](Include--Common--brain), [resident_event_handler](Include--Common--resident_event_handler), [sharedplayer](Include--Common--sharedplayer), [widget_records](Include--Menu--widget_records), [types](Include--types)
- Used By: [reselect](Source--Ai--Nav--reselect)
- Related Blobs: none
