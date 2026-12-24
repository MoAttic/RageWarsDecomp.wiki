<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Texture--archive_image_records) | [Up](Home) | [Next](Include--Texture--cartridge_dma_and_audio_timing_views)

# cache_recycleloadrequest

Source: `Include/Texture/cache_recycleloadrequest.h`

## Data

### struct EntryList

```c
struct EntryList
```

List of cache eviction entries.

Behavior:

- The cache reads the first eviction entry through this layout.

### struct ResourceLoadWorker

```c
struct ResourceLoadWorker
```

Resource-loader thread, its request queue, message slots and stack.

Behavior:

- The resource loader thread keeps its request queue, messages, stack and last request frame in this record.

### struct ResourceRequest

```c
struct ResourceRequest
```

Request to the resource loader.

Behavior:

- The loader calls the dispatch function with its argument and answers on the reply queue.

## Functions

None.

---

## Related

- Uses: [runtime_declarations](Include--Common--runtime_declarations), [types](Include--types)
- Used By: [decmprsr](Source--Engine--Cache--decmprsr)
- Related Blobs: none
