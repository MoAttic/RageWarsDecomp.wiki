<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Texture--cache_recycleloadrequest) | [Up](Home) | [Next](Include--Texture--textload_loadtextureframe)

# cartridge_dma_and_audio_timing_views

Source: `Include/Texture/cartridge_dma_and_audio_timing_views.h`

## Data

### struct AudioInitializeTiming

```c
struct AudioInitializeTiming
```

Timing of the audio initialization.

Behavior:

- Audio setup reads the frequency, frame time and sample count from this record.

### struct Chunk

```c
struct Chunk
```

One cartridge read chunk.

Behavior:

- The loader reads the source address, destination, length, queue and value of a chunk from this record.

### struct CartridgeReadRequest

```c
struct CartridgeReadRequest
```

Queued cartridge read.

Behavior:

- The cartridge reader reads the device address, buffer, size, reply and links of a request from this record.

### struct SoundVoiceGroupRecord

```c
struct SoundVoiceGroupRecord
```

Voice group of a sound.

Behavior:

- The voice allocator reads the exclusive key, priority and flags of a group from this record.

### struct AudioDmaState

```c
struct AudioDmaState
```

The audio DMA state (libultra dmaNew pattern): the in-use and free cartridge read windows.

Behavior:

- The audio DMA code keeps the lists of used and free read windows in this record.

### struct CacheCountdownEntry

```c
struct CacheCountdownEntry
```

Cache entry with a countdown.

Behavior:

- The cache walks the entries by their next link and reads their state.

## Functions

None.

---

## Related

- Uses: [cartridgereadworker](Include--Common--cartridgereadworker), [runtime_declarations](Include--Common--runtime_declarations), [sky_layers](Include--Common--sky_layers), [types](Include--types)
- Used By: [sky](Source--Camera--sky), [audioworld](Source--Engine--Audio--audioworld), [loader](Source--Engine--Cache--loader), [geometry](Source--Engine--geometry), [particle](Source--Engine--particle), [Source/Engine/session](Source--Engine--session), [linked](Source--Ui--Tsmos--Smp--linked)
- Related Blobs: none
