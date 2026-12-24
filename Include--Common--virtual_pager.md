<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--vector4f) | [Up](Home) | [Next](Include--Common--weapon_marker_and_profile_views)

# virtual_pager

Source: `Include/Common/virtual_pager.h`

## Data

### struct PagerSlotLookupStorage

```c
struct PagerSlotLookupStorage
```

The mapping slot bytes of the pager, g_pagerSlotLookupStorage.

Behavior:

- Byte view that starts at the slot member of the first page mapping; 16 bytes apart are the next mappings.

### struct ResourcePageMapping

```c
struct ResourcePageMapping
```

One page buffer of the resource pager and the virtual page it holds.

Behavior:

- The mappings form a list from the least to the most recently used.

### struct Region

```c
struct Region
```

A virtual address region backed by cartridge pages.

Behavior:

- The pager resolves a fault by finding the region whose page range holds the address.

### struct Channels

```c
struct Channels
```

Page load job block, also named ResourcePageJob.

Behavior:

- A free job waits in the pager's job queue; a filled one goes to the load worker and back.

### struct SlotVirtualInitializePagerEuroExtended

```c
struct SlotVirtualInitializePagerEuroExtended
```

Page mapping storage of the pager state.

Behavior:

- Each entry is one resource page mapping.

### struct PagerCounters

```c
struct PagerCounters
```

Pager statistics, the first 0x20 bytes of the pager state.

Behavior:

- Vhandler_GetPagerCounters copies the record out whole.

### struct NodeVirtualFindRegionForPage

```c
struct NodeVirtualFindRegionForPage
```

A region as the page search reads it.

Behavior:

- Exposes the link and the page range.

## Functions

None.

---

## Related

- Uses: [aiprofile](Include--Common--aiprofile), [sharedplayer](Include--Common--sharedplayer), [types](Include--types)
- Used By: [navigation_actor_search_views](Include--Common--navigation_actor_search_views), [runtime_declarations](Include--Common--runtime_declarations), [sky_postscreenmessage](Include--Sched--sky_postscreenmessage), [vhandler](Source--Engine--Virtual--vhandler)
- Related Blobs: none
