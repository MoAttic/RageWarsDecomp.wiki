<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Engine--Audio--channel_layouts) | [Up](Home) | [Next](Include--Engine--Instance--gobjinst_layouts)

# mutex_layouts

Source: `Include/Engine/Cache/mutex_layouts.h`

## Data

### struct Object

```c
struct Object
```

A recursive style lock made of a message queue, its slot and a depth count.

Behavior:

- A task that finds depth above one MUST wait for a message on the queue.

## Functions

None.

---

## Related

- Uses: [types](Include--types)
- Used By: [mutex](Source--Engine--Cache--mutex)
- Related Blobs: none
