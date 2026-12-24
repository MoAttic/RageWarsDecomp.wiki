<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--localdecoderange) | [Up](Home) | [Next](Include--Common--match_settings)

# manager

Source: `Include/Common/manager.h`

## Data

### struct CMemEntry

```c
struct CMemEntry
```

No docblock yet.

Behavior:

- Cache entry for a managed resource, recording its size, reference count, last use, owner, key and load callback.

### struct CachedResource

```c
struct CachedResource
```

No docblock yet.

Behavior:

- Cached resource node holding the data pointer, data size, use count, flags, stamp and owning load request.

### struct ResourceLoadRequest

```c
struct ResourceLoadRequest
```

No docblock yet.

Behavior:

- Queued request to load a resource, with its node, optional companion resource, key, priority, owner bank and reply queue.

### struct ResourceHashEntry

```c
struct ResourceHashEntry
```

No docblock yet.

Behavior:

- Chained hash table entry mapping a resource key to its load request.

### struct NodeCacheRunResourceCompletionWorker

```c
struct NodeCacheRunResourceCompletionWorker
```

No docblock yet.

Behavior:

- Cache node view read when a resource load completes, exposing the data pointer, count and flags.

### struct RequestCacheRunResourceCompletionWorker

```c
struct RequestCacheRunResourceCompletionWorker
```

No docblock yet.

Behavior:

- Load request view read when a resource load completes, exposing the cache node pointer and request flags.

## Functions

None.

---

## Related

- Uses: [resident_event_handler](Include--Common--resident_event_handler), [runtime_declarations](Include--Common--runtime_declarations), [types](Include--types)
- Used By: [heap_arena](Include--Common--heap_arena), [navigation_actor_search_views](Include--Common--navigation_actor_search_views), [propgeometry](Include--Common--propgeometry), [runtime_declarations](Include--Common--runtime_declarations), [Source/Engine/Cache/cache](Source--Engine--Cache--cache)
- Related Blobs: none
