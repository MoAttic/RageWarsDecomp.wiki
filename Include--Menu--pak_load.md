<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Menu--pak_directory_views) | [Up](Home) | [Next](Include--Menu--pak_preview_views)

# pak_load

Source: `Include/Menu/pak_load.h`

## Data

### struct Dialog

```c
struct Dialog
```

No docblock yet.

## Functions

### rw_pak_profile_name

```c
static __inline__ char *rw_pak_profile_name(struct Shared_Game *settings);
```

No docblock yet.

### rw_pak_block_name

```c
static __inline__ char *rw_pak_block_name(struct Shared_Game *settings);
```

No docblock yet.

### rw_pak_company

```c
static __inline__ char *rw_pak_company(struct Shared_Game *settings);
```

No docblock yet.

### rw_pak_game_code

```c
static __inline__ char *rw_pak_game_code(struct Shared_Game *settings);
```

No docblock yet.

### rw_pak_invalid_name

```c
static __inline__ char *rw_pak_invalid_name(struct Shared_Game *settings);
```

No docblock yet.

### rw_pak_note_text

```c
static __inline__ u8 *rw_pak_note_text(struct Shared_Game *settings);
```

No docblock yet.

### rw_pak_loaded_block_dialog

```c
static __inline__ struct Dialog *rw_pak_loaded_block_dialog(void);
```

No docblock yet.

### rw_pak_selected_block_dialog

```c
static __inline__ struct Dialog *rw_pak_selected_block_dialog(void);
```

No docblock yet.

### rw_pak_loaded_profile_dialog

```c
static __inline__ struct Dialog *rw_pak_loaded_profile_dialog(void);
```

No docblock yet.

### rw_pak_selected_profile_dialog

```c
static __inline__ struct Dialog *rw_pak_selected_profile_dialog(void);
```

No docblock yet.

### rw_pak_other_note_dialog

```c
static __inline__ struct Dialog *rw_pak_other_note_dialog(void);
```

No docblock yet.

### rw_pak_load_error_dialog

```c
static __inline__ struct Dialog *rw_pak_load_error_dialog(void);
```

No docblock yet.

### rw_pak_loaded_profile

```c
static __inline__ struct Saved *rw_pak_loaded_profile(void);
```

No docblock yet.

---

## Related

- Uses: [pak_menu](Include--Common--pak_menu), [pak_profile_load](Include--Common--pak_profile_load), [player_message_menu](Include--Common--player_message_menu), [shared_optionsscreen](Include--Common--shared_optionsscreen)
- Used By: [Source/Ai/Devices/movingai](Source--Ai--Devices--movingai), [cbarrel](Source--Ai--cbarrel), [Source/Ai/player](Source--Ai--player), [weaponai](Source--Ai--weaponai), [Source/Frontend/match](Source--Frontend--match), [profile](Source--Menu--Pak--profile), [prompt](Source--Menu--Pak--prompt), [snapshot](Source--Menu--Pak--snapshot), [timer](Source--Menu--Pak--timer), [items](Source--Menu--items), [Source/Menu/pak](Source--Menu--pak), [Source/Ovlgame/player](Source--Ovlgame--player), [pakinterfacescreen](Source--Ui--Tsmos--Screens--pakinterfacescreen)
- Related Blobs: none
