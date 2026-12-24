<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--audio_effect_chain) | [Up](Home) | [Next](Include--Common--audio_loaddecodedsamples)

# audio_initialize

Source: `Include/Common/audio_initialize.h`

## Data

### struct AudioTask

```c
struct AudioTask
```

No docblock yet.

Behavior:

- Audio task submitted to the RSP. Holds the type and flags plus address and size pairs for boot, code, data, stack, output, command list and yield buffers.

### struct AudioWork

```c
struct AudioWork
```

No docblock yet.

Behavior:

- Work item for one audio frame. Holds the sample buffer, the audio task, the reply message queue and the message pointer.

### struct AudioCacheEntry

```c
struct AudioCacheEntry
```

No docblock yet.

Behavior:

- Entry of the audio buffer cache. Holds next and previous links, a state word and the buffer pointer at offset 0x10.

## Functions

None.

---

## Related

- Uses: [runtime_declarations](Include--Common--runtime_declarations), [types](Include--types)
- Used By: [runtime_declarations](Include--Common--runtime_declarations)
- Related Blobs: none
