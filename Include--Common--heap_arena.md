<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--group) | [Up](Home) | [Next](Include--Common--hud_effects)

# heap_arena

Source: `Include/Common/heap_arena.h`

## Data

### struct CacheEvictionEntry

```c
struct CacheEvictionEntry
```

No docblock yet.

Behavior:

- Resource cache entry considered for eviction, holding flags, a usage stamp and the next entry link.

### struct HeapArenaBlock

```c
struct HeapArenaBlock
```

No docblock yet.

Behavior:

- Block header in the heap arena, holding free list links, physical neighbour links, an offset and a size.

### struct HeapArenaBlockList

```c
struct HeapArenaBlockList
```

No docblock yet.

Behavior:

- List header of heap arena blocks holding the head and tail pointers.

### struct CacheHashEntry

```c
struct CacheHashEntry
```

No docblock yet.

Behavior:

- Hash chain entry of the resource cache, mapping a key to its resource load request with an index and the next entry link.

### struct HeapAllocationBlock

```c
struct HeapAllocationBlock
```

No docblock yet.

Behavior:

- Allocation header in the heap, holding free and used list links, the block size, a free flag and the payload that follows.

## Functions

None.

---

## Related

- Uses: [manager](Include--Common--manager), [types](Include--types)
- Used By: [sequencer](Source--Engine--Audio--sequencer), [decmprsr](Source--Engine--Cache--decmprsr), [heap](Source--Engine--Cache--heap)
- Related Blobs: none
