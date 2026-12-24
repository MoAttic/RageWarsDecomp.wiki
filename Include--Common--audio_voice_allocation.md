<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--audio_loaddecodedsamples) | [Up](Home) | [Next](Include--Common--box_contact)

# audio_voice_allocation

Source: `Include/Common/audio_voice_allocation.h`

## Data

### struct AudioVoiceAllocationUpdate

```c
struct AudioVoiceAllocationUpdate
```

Queued filter update sent when a voice is stolen or freed: volume ramp, stop or free.

Behavior:

- The voice filter MUST apply it at its delta time.

### struct AudioIntegerControlUpdate

```c
struct AudioIntegerControlUpdate
```

Queued voice update carrying one integer setting.

Behavior:

- The filter MUST apply the value at its delta time.

### struct AudioPitchControlUpdate

```c
struct AudioPitchControlUpdate
```

Queued voice update carrying a pitch ratio.

Behavior:

- The filter MUST apply the ratio at its delta time.

## Functions

None.

---

## Related

- Uses: [synth_player_and_voice_records](Include--Audio--synth_player_and_voice_records), [runtime_declarations](Include--Common--runtime_declarations), [types](Include--types)
- Used By: [rangenode](Include--Render--rangenode)
- Related Blobs: none
