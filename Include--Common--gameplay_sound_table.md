<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--gameplay_settings) | [Up](Home) | [Next](Include--Common--gameplay_transition)

# gameplay_sound_table

Source: `Include/Common/gameplay_sound_table.h`

## Data

### struct GameplaySoundEntry

```c
struct GameplaySoundEntry
```

No docblock yet.

Behavior:

- Sound table entry pairing a pointer to the sound value with a hook value for one gameplay event.

## Functions

### gameplaySoundHook

```c
static inline s32 gameplaySoundHook(s32 index);
```

Returns the hook value of a gameplay sound entry, from the message table in the PAL builds and the sound table elsewhere.

Parameters:

- `index`: Sound entry index.

Returns: The hook value of the entry.

### gameplaySoundWeight

```c
static inline f32 gameplaySoundWeight(void);
```

Returns the gameplay sound weight, a table value in the PAL builds and a fixed constant elsewhere.

Returns: The gameplay sound weight.

### triggerSoundWeight

```c
static inline f32 triggerSoundWeight(void);
```

Returns the trigger sound weight, a PAL table value or the fixed constant of the other builds.

Returns: The trigger sound weight.

---

## Related

- Uses: [menu_match_globals](Include--Common--menu_match_globals), [types](Include--types)
- Used By: [actionai](Source--Ai--Devices--actionai), [events](Source--Engine--events), [link](Source--Engine--link), [trigger_links](Source--Engine--trigger_links), [volume](Source--Engine--volume)
- Related Blobs: none
