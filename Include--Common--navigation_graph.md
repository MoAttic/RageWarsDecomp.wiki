<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--navigation_actor_search_views) | [Up](Home) | [Next](Include--Common--navigation_node_and_route_views)

# navigation_graph

Source: `Include/Common/navigation_graph.h`

## Data

### struct NavigationBuffer

```c
struct NavigationBuffer
```

No docblock yet.

### struct NavigationPoint

```c
struct NavigationPoint
```

No docblock yet.

### struct NavigationPortal

```c
struct NavigationPortal
```

No docblock yet.

### struct NavigationSearchNode

```c
struct NavigationSearchNode
```

No docblock yet.

### struct CNavData_t

```c
struct CNavData_t (typedef CNavData)
```

No docblock yet.

## Functions

### navigationRecord

```c
static __inline__ void *navigationRecord(struct NavigationBuffer *table, s32 index);
```

No docblock yet.

### navigation_attributes

```c
static __inline__ u32 navigation_attributes(const struct NavigationPoint *point);
```

No docblock yet.

### navigation_point_flags

```c
static __inline__ u16 navigation_point_flags(const struct NavigationPoint *point);
```

No docblock yet.

### navigation_point_object_id

```c
static __inline__ u16 navigation_point_object_id(const struct NavigationPoint *point);
```

No docblock yet.

### navigation_point_clear_flags

```c
static __inline__ void navigation_point_clear_flags(struct NavigationPoint *point, u16 flags);
```

No docblock yet.

---

## Related

- Uses: [sharedplayer](Include--Common--sharedplayer), [types](Include--types)
- Used By: [shared_pickupgoalnode](Include--Ai--shared_pickupgoalnode), [navigation_node_and_route_views](Include--Common--navigation_node_and_route_views), [world](Include--Common--world)
- Related Blobs: none
