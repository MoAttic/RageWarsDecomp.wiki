<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Source--Engine--Audio--AUDIOMGR) | [Up](Home) | [Next](Source--Engine--Audio--T2SoundElement)

# RAXPlayer

Source: `Include/Engine/Audio/RAXPlayer.h`, `Source/Engine/Audio/RAXPlayer.c`

## Data

### struct DialogPlayerState

```c
struct DialogPlayerState
```

No docblock yet.

## Functions

### Audio_UpdateDialogPlayer

```c
void Audio_UpdateDialogPlayer(DialogPlaybackPlayer *player);
```

No docblock yet.

### pick

```c
static inline s32 pick(BankAudioStartDialogGroup *bank, s32 group);
```

No docblock yet.

### restart

```c
static inline void restart(DialogGroupPlayer *player);
```

No docblock yet.

### Audio_StartDialogGroup

```c
s32 Audio_StartDialogGroup(DialogGroupPlayer *player, s32 group, f32 scale, int pan);
```

No docblock yet.

### Audio_InitializeDialogPlayer

```c
void Audio_InitializeDialogPlayer(struct DialogPlayerState *record, s32 resource);
```

No docblock yet.

### Audio_StopDialogPlayer

```c
void Audio_StopDialogPlayer(void *dialogPlayer);
```

No docblock yet.

### Audio_ChooseSequenceVariant

```c
s32 Audio_ChooseSequenceVariant(void **dialogPlayer, s16 id, s16 avoid);
```

No docblock yet.

### Audio_LoadDialogMetadata

```c
void Audio_LoadDialogMetadata(void *dialogPlayer, s32 songIndex);
```

No docblock yet.

### Audio_StopDialogPlayerUnlocked

```c
void Audio_StopDialogPlayerUnlocked(void *dialogPlayer);
```

No docblock yet.

---

## Related

- Uses: [song_player_views](Include--Audio--song_player_views), [self](Include--Common--self), [soundvoicepool](Include--Common--soundvoicepool), [types](Include--types), [defs](Source--Engine--defs)
- Used By: [externs](Include--Audio--externs), [audioworld](Source--Engine--Audio--audioworld)
- Related Blobs: none
