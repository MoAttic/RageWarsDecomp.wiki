<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--audio_loaddecodedsamples) | [Up](Home) | [Next](Include--Common--box_contact)

# audio_voice_allocation

Source: `Include/Common/audio_voice_allocation.h`

## Data

### struct AudioVoiceAllocationUpdate

```c
struct AudioVoiceAllocationUpdate
```

No docblock yet.

Behavior:

- Queued update used during voice allocation. Holds the next link, delta time, update type and two data unions of float or int.

### struct AudioIntegerControlUpdate

```c
struct AudioIntegerControlUpdate
```

No docblock yet.

Behavior:

- Queued control update that carries an integer value. Holds the next link, delta time, update type and the value at offset 0xC.

### struct AudioPitchControlUpdate

```c
struct AudioPitchControlUpdate
```

No docblock yet.

Behavior:

- Queued control update that carries a pitch. Holds the next link, delta time, update type and the float pitch at offset 0xC.

### struct Limit

```c
struct Limit
```

No docblock yet.

Behavior:

- View of a virtual voice exposing its limit value at offset 0x16.

## Functions

None.

---

## Related

- Uses: [synth_player_and_voice_records](Include--Audio--synth_player_and_voice_records), [runtime_declarations](Include--Common--runtime_declarations), [types](Include--types)
- Used By: [rangenode](Include--Render--rangenode)
- Related Blobs: none
