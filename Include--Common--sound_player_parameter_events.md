<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--snapshot_actor) | [Up](Home) | [Next](Include--Common--soundvoicepool)

# sound_player_parameter_events

Source: `Include/Common/sound_player_parameter_events.h`

## Data

### struct SoundPlayerWordParameterEvent

```c
struct SoundPlayerWordParameterEvent
```

No docblock yet.

Behavior:

- Sound player event that sets a parameter to a float value at a given event time.

### struct ALSndpEvent

```c
struct ALSndpEvent
```

No docblock yet.

Behavior:

- Sound player event union read either as a full audio library event message or as a type and state pointer pair.

### struct SoundPlayerByteParameterEvent

```c
struct SoundPlayerByteParameterEvent
```

No docblock yet.

Behavior:

- Sound player event that sets a parameter to a signed byte value at a given event time.

## Functions

None.

---

## Related

- Uses: [runtime_declarations](Include--Common--runtime_declarations), [types](Include--types)
- Used By: [audio_context](Include--Common--audio_context), [cartridgereadworker](Include--Common--cartridgereadworker)
- Related Blobs: none
