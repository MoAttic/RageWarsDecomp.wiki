<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--pak_player_panel) | [Up](Home) | [Next](Include--Common--pak_save_text)

# pak_profile_load

Source: `Include/Common/pak_profile_load.h`

## Data

### struct OwnerPakBeginProfileLoad

```c
struct OwnerPakBeginProfileLoad
```

The entries of the profile load menu, up to the flags of entry 20.

Behavior:

- The load handlers MUST treat the owner of the menu as its entry array.

### struct PakRecord

```c
struct PakRecord
```

One pak slot record with its present flag and motor file system handle.

Behavior:

- A probe MUST set present only when the handle was initialised.

## Functions

None.

---

## Related

- Uses: [sharedplayer](Include--Common--sharedplayer), [built_menu](Include--Menu--built_menu), [types](Include--types)
- Used By: [pak_load](Include--Menu--pak_load), [Source/Engine/session](Source--Engine--session), [note](Source--Menu--Pak--note)
- Related Blobs: none
