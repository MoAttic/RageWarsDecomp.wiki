<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Audio--synth_player_and_voice_records) | [Up](Home) | [Next](Include--Cache--cache_allocresourceblock)

# voice_and_spatial_source_views

Source: `Include/Audio/voice_and_spatial_source_views.h`

## Data

### struct SoundEnvelope

```c
struct SoundEnvelope (typedef __attribute__)
```

Envelope of a sound.

Behavior:

- A sound's volume moves from its initial to its target value over the given frames.

### struct ViewChannelUpdateVoicePlayback

```c
struct ViewChannelUpdateVoicePlayback
```

Channel fields the voice playback update reads.

Behavior:

- The update reads the slot, handle, frame, finished flag, priority, time, position and distance mode of the voice through this layout.

### struct Emitter

```c
struct Emitter
```

Sound emitter fields.

Behavior:

- Spatial sound reads the emitter's level, position, distance, last distance, id, scene and reset flag through this layout.

### struct SoundSpatialSource

```c
struct SoundSpatialSource
```

Position and attenuation curve of a spatial sound source.

Behavior:

- Spatial sound reads the source position and attenuation curve from this layout.

### struct ViewChannelUpdateVoicePitch

```c
struct ViewChannelUpdateVoicePitch
```

Channel fields the voice pitch update reads.

Behavior:

- The pitch update reads the slot, motion, angles, pitch, pitch step, flags, context and scale of the voice through this layout.

### struct VoiceChannelUpdateVoicePan

```c
struct VoiceChannelUpdateVoicePan
```

Channel fields the voice pan update reads.

Behavior:

- The pan update reads the index, volume parameters, position, target, delay, value, step, flags and owner of the voice through this layout.

## Functions

None.

---

## Related

- Uses: [audio_context](Include--Common--audio_context), [runtime_declarations](Include--Common--runtime_declarations), [sharedplayer](Include--Common--sharedplayer), [types](Include--types)
- Used By: none
- Related Blobs: none
