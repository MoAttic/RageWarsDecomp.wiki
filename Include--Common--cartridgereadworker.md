<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--camera_shake) | [Up](Home) | [Next](Include--Common--ccollisioninfo2_t)

# cartridgereadworker

Source: `Include/Common/cartridgereadworker.h`

## Data

### struct Voice

```c
struct Voice
```

No docblock yet.

Behavior:

- Holds one playing sound voice with its sound handle and keys, stereo levels, attenuation, priority, position, envelope and release flags.

### struct VoicePool

```c
struct VoicePool
```

No docblock yet.

Behavior:

- Pool of seventeen voices that starts with the audio context which owns them.

### struct CartridgeReadWorker

```c
struct CartridgeReadWorker
```

No docblock yet.

Behavior:

- Holds the cartridge read thread with its request and completion message queues, its stack and the available and pending request lists.

### struct Window

```c
struct Window
```

No docblock yet.

Behavior:

- Describes one audio sample DMA window as a linked list node with a ROM base address, the frame it was used and its buffer.

### struct CacheEntry

```c
struct CacheEntry
```

No docblock yet.

Behavior:

- Holds one audio cache entry as a linked list node with a lookup key, a state, a size and 128 bytes of cached data.

## Functions

None.

---

## Related

- Uses: [albank_s](Include--Common--albank_s), [resident_event_handler](Include--Common--resident_event_handler), [runtime_declarations](Include--Common--runtime_declarations), [sound_player_parameter_events](Include--Common--sound_player_parameter_events), [vector](Include--Common--vector), [types](Include--types)
- Used By: [audio_context](Include--Common--audio_context), [navigation_actor_search_views](Include--Common--navigation_actor_search_views), [runtime_declarations](Include--Common--runtime_declarations), [cartridge_dma_and_audio_timing_views](Include--Texture--cartridge_dma_and_audio_timing_views), [AUDIOMGR](Source--Engine--Audio--AUDIOMGR), [mutex](Source--Engine--Cache--mutex)
- Related Blobs: none
