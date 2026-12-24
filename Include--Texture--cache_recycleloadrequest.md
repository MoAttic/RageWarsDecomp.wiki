<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Texture--archive_image_records) | [Up](Home) | [Next](Include--Texture--cartridge_dma_and_audio_timing_views)

# cache_recycleloadrequest

Source: `Include/Texture/cache_recycleloadrequest.h`

## Data

### struct EntryList

```c
struct EntryList
```

Ends of the resource recency list.

Behavior:

- Views the head and tail of g_resourceRecencyList; eviction walks from the tail toward the head.

### struct ResourceLoadWorker

```c
struct ResourceLoadWorker
```

Resource loader thread with its request queue, message slots and stack.

Behavior:

- The loader thread takes requests from the queue and stamps the frame of the one it dispatches.

### struct ResourceRequest

```c
struct ResourceRequest
```

A load request as the resource loader thread sees it.

Behavior:

- The loader calls dispatch with argument and the request, then posts the request on replyQueue.

## Functions

None.

---

## Related

- Uses: [runtime_declarations](Include--Common--runtime_declarations), [types](Include--types)
- Used By: [decmprsr](Source--Engine--Cache--decmprsr)
- Related Blobs: none
