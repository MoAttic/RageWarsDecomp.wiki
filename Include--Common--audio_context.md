<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--argb_color) | [Up](Home) | [Next](Include--Common--audio_effect_chain)

# audio_context

Source: `Include/Common/audio_context.h`

## Data

### struct AudioMetadataRecord

```c
struct AudioMetadataRecord
```

Metadata record of the sound bank.

Behavior:

- One 12 byte entry of a metadata section; its layout depends on the section that holds it.

### struct VoiceQueueNode

```c
struct VoiceQueueNode
```

Voice waiting in the context queue.

Behavior:

- Holds the previous and next links of a priority ordered list and the voice record that waits. The list head is a sentinel node inside the context.

### struct GameAudioContext

```c
struct GameAudioContext
```

Global audio context of the game.

Behavior:

- Holds the sound bank, player and voice pool, selected sound state, sequence and instrument data, metadata sections and mix settings.

Invariants:

- The voice pool starts at 0x1DB8 and the spare record is voice 16.

## Functions

None.

---

## Related

- Uses: [albank_s](Include--Common--albank_s), [cartridgereadworker](Include--Common--cartridgereadworker), [channel_set](Include--Common--channel_set), [sound_player_parameter_events](Include--Common--sound_player_parameter_events), [types](Include--types), [mutex](Source--Engine--Cache--mutex)
- Used By: [externs](Include--Audio--externs), [voice_and_spatial_source_views](Include--Audio--voice_and_spatial_source_views), [listnode](Include--Common--listnode), [runtime_declarations](Include--Common--runtime_declarations), [RAXPlayer](Source--Engine--Audio--RAXPlayer)
- Related Blobs: none
