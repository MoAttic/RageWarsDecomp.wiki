<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--argb_color) | [Up](Home) | [Next](Include--Common--audio_effect_chain)

# audio_context

Source: `Include/Common/audio_context.h`

## Data

### struct AudioMetadataRecord

```c
struct AudioMetadataRecord
```

No docblock yet.

Behavior:

- One 12 byte entry of a metadata section of the sound bank.

### struct VoiceQueueNode

```c
struct VoiceQueueNode
```

No docblock yet.

Behavior:

- Voice waiting in the context queue. Holds previous and next links and the priority, and the queue head is a sentinel node inside the context.

### struct GameAudioContext

```c
struct GameAudioContext
```

No docblock yet.

Behavior:

- Global audio context of the game. Holds the sound bank, player and voice pool, selected sound state, sequence and instrument data, metadata sections and mix settings.

## Functions

None.

---

## Related

- Uses: [albank_s](Include--Common--albank_s), [cartridgereadworker](Include--Common--cartridgereadworker), [channel_set](Include--Common--channel_set), [sound_player_parameter_events](Include--Common--sound_player_parameter_events), [types](Include--types), [mutex](Source--Engine--Cache--mutex)
- Used By: [externs](Include--Audio--externs), [voice_and_spatial_source_views](Include--Audio--voice_and_spatial_source_views), [runtime_declarations](Include--Common--runtime_declarations), [RAXPlayer](Source--Engine--Audio--RAXPlayer)
- Related Blobs: none
