<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Audio--list_and_channel_views) | [Up](Home) | [Next](Include--Audio--synth_player_and_voice_records)

# song_player_views

Source: `Include/Audio/song_player_views.h`

## Data

### struct SongHeader

```c
struct SongHeader
```

Tempo and volume of a song.

Behavior:

- A song starts at the tempo and volume this header holds.

### struct DialogGroupPlayer

```c
struct DialogGroupPlayer
```

Player state of a dialog group.

Behavior:

- Dialog group playback reads and writes the bank, request, state, group, song, speed, volume and id through this layout.

### struct DialogPlaybackPlayer

```c
struct DialogPlaybackPlayer
```

Player state of a dialog playback.

Behavior:

- Dialog playback reads and writes the bank, state, loop, song, speed, priority, id, tempo scale and volume through this layout.

## Functions

None.

---

## Related

- Uses: [types](Include--types)
- Used By: [RAXPlayer](Source--Engine--Audio--RAXPlayer)
- Related Blobs: none
