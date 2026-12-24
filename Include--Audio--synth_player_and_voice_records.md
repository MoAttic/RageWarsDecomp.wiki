<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Audio--song_player_views) | [Up](Home) | [Next](Include--Audio--voice_and_spatial_source_views)

# synth_player_and_voice_records

Source: `Include/Audio/synth_player_and_voice_records.h`

## Data

### struct ALPlayer_s14

```c
struct ALPlayer_s14
```

Client of the audio synthesizer in a timed list.

Behavior:

- The synthesizer calls the player's handler when its call time arrives, and keeps the samples left until then.

## Functions

None.

---

## Related

- Uses: [small_records](Include--Common--small_records), [types](Include--types)
- Used By: [audio_voice_allocation](Include--Common--audio_voice_allocation), [contreadformat](Include--Common--contreadformat)
- Related Blobs: none
