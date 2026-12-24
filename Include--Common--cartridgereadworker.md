<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--camera_shake) | [Up](Home) | [Next](Include--Common--ccollisioninfo2_t)

# cartridgereadworker

Source: `Include/Common/cartridgereadworker.h`

## Data

### struct VoicePitchSweep

```c
struct VoicePitchSweep
```

Pitch ramp of a voice.

Behavior:

- Holds the packed start pitch, ramp pitch and target pitch, the step count and start delay, and the current ramp value with its step per frame.

Invariants:

- The three u16 pitches are the high halves of floats; readers MUST expand them before use.

### struct VoiceGainSweep

```c
struct VoiceGainSweep
```

Volume ramp of a voice.

Behavior:

- Holds the packed start, ramp and target levels, the frame counts and the current level with its step.

Invariants:

- The three u16 levels are the high halves of floats; readers MUST expand them before use.

### struct VoicePanSweep

```c
struct VoicePanSweep
```

Pan ramp of a voice.

Behavior:

- Holds the sweeping flag, the packed levels of the pan envelope, the frame counts and the current pan with its step.

### struct Voice

```c
struct Voice
```

One sound voice, playing or queued.

Behavior:

- Holds the sound handle slot and keys, the volume mix, position, attenuation curve, the pitch, volume and pan ramps, the state flags, the owning context and the volume scale.

### struct VoicePool

```c
struct VoicePool
```

Voice pool of an audio context.

Behavior:

- Starts with the context that owns it, followed by 16 playing voices and one spare record.

### struct CartridgeReadWorker

```c
struct CartridgeReadWorker
```

Cartridge read worker.

Behavior:

- Holds the cartridge read thread with its request and completion message queues, its stack and the available and pending request lists.

### struct Window

```c
struct Window
```

Audio sample DMA window.

Behavior:

- Describes one window as a linked list node with a ROM base address, the frame it was used and its buffer.

### struct CacheEntry

```c
struct CacheEntry
```

Cached copy of an audio block.

Behavior:

- Holds one entry as a linked list node with a lookup key, a countdown, a size and 128 bytes of cached data.

## Functions

None.

---

## Related

- Uses: [albank_s](Include--Common--albank_s), [resident_event_handler](Include--Common--resident_event_handler), [runtime_declarations](Include--Common--runtime_declarations), [sound_player_parameter_events](Include--Common--sound_player_parameter_events), [vector](Include--Common--vector), [types](Include--types)
- Used By: [audio_context](Include--Common--audio_context), [navigation_actor_search_views](Include--Common--navigation_actor_search_views), [runtime_declarations](Include--Common--runtime_declarations), [channel_layouts](Include--Engine--Audio--channel_layouts), [cartridge_dma_and_audio_timing_views](Include--Texture--cartridge_dma_and_audio_timing_views), [AUDIOMGR](Source--Engine--Audio--AUDIOMGR), [channel](Source--Engine--Audio--channel), [mutex](Source--Engine--Cache--mutex)
- Related Blobs: none
