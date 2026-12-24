<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--actor_header) | [Up](Home) | [Next](Include--Common--actorresourceheader)

# actorrec

Source: `Include/Common/actorrec.h`

## Data

### struct ObjNavComputeScaledPointCentroid

```c
struct ObjNavComputeScaledPointCentroid
```

No docblock yet.

Behavior:

- Scratch view for the scaled point centroid computation. Holds up to ten input points, their count and the resulting centroid.

### struct NavigationStage

```c
struct NavigationStage
```

No docblock yet.

Behavior:

- One leg of a navigation route. Stores the source node, destination node and the distance between them.

### struct SelectionNavAppendDirectionalRouteStage

```c
struct SelectionNavAppendDirectionalRouteStage
```

No docblock yet.

Behavior:

- Working state for appending a directional route stage. Holds candidate ids and objects, up to ten stages with directions, and the result vector.

### struct BallisticInstance

```c
struct BallisticInstance
```

No docblock yet.

Behavior:

- Full ballistic instance. Extends the 20 byte instance header with the trajectory mode stored at 0x62E.

### struct ActorRec

```c
struct ActorRec
```

No docblock yet.

Behavior:

- Ballistic aiming record of an actor. Holds the instance pointer, pitch history, destination, trajectory flags and the pitch search bounds.

### struct ObjNavFindSpecialLinkedCandidate

```c
struct ObjNavFindSpecialLinkedCandidate
```

No docblock yet.

Behavior:

- Working state for finding a special linked navigation candidate. Holds four node ids, a hit count, the chosen node and a pending count.

### struct BallisticResourceKeys

```c
struct BallisticResourceKeys
```

No docblock yet.

Behavior:

- Ballistic resource section returned by SetN64_GetPackSection for selector 1. Holds a tag, a count and the array of resource keys.

### struct BallisticResourceRecords

```c
struct BallisticResourceRecords
```

No docblock yet.

Behavior:

- Ballistic resource section returned by SetN64_GetPackSection for selector 2. Holds a tag, a count and the array of particle descriptors.

## Functions

None.

---

## Related

- Uses: [aiprofile](Include--Common--aiprofile), [resident_event_handler](Include--Common--resident_event_handler), [sharedplayer](Include--Common--sharedplayer), [widget_records](Include--Menu--widget_records), [types](Include--types)
- Used By: [reselect](Source--Ai--Nav--reselect)
- Related Blobs: none
