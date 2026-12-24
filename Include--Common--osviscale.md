<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--osthread_s) | [Up](Home) | [Next](Include--Common--output)

# osviscale

Source: `Include/Common/osviscale.h`

## Data

### struct __OSViScale

```c
struct __OSViScale
```

No docblock yet.

Behavior:

- Holds one axis of the video interface scale as a float factor, an offset and the packed scale register value.

### struct __OSViContext

```c
struct __OSViContext
```

No docblock yet.

Behavior:

- Holds the libultra video interface context with state, retrace count, frame buffer, mode, control, message queue and X and Y scales.

### struct VideoDeviceManager

```c
struct VideoDeviceManager
```

No docblock yet.

Behavior:

- Holds a libultra device manager with its active flag, thread, command, event and access queues and the DMA and extended DMA handlers.

## Functions

None.

---

## Related

- Uses: [types](Include--types)
- Used By: [navigation_actor_search_views](Include--Common--navigation_actor_search_views), [runtime_declarations](Include--Common--runtime_declarations), [frontend_address_symbols](Include--Frontend--frontend_address_symbols), [engine_data_source](Include--System--engine_data_source), [trigger_links](Source--Engine--trigger_links), [volume](Source--Engine--volume), [Source/Frontend/game](Source--Frontend--game), [resident](Source--Frontend--resident), [timed](Source--Frontend--timed), [Source/Menu/Items/player](Source--Menu--Items--player), [sound](Source--Menu--sound), [initial](Source--Multi--initial), [item](Source--Multi--item), [Source/Ovlgame/scene](Source--Ovlgame--scene), [Source/frontend](Source--frontend), [Source/menu](Source--menu), [options](Source--options), [pickup](Source--pickup)
- Related Blobs: none
