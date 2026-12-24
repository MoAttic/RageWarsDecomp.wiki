<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--pak_player_panel) | [Up](Home) | [Next](Include--Common--pak_save_text)

# pak_profile_load

Source: `Include/Common/pak_profile_load.h`

## Data

### struct OwnerPakBeginProfileLoad

```c
struct OwnerPakBeginProfileLoad
```

No docblock yet.

Behavior:

- Views the owner of a profile load and exposes its flags word at offset 0x328.

### struct PakRecord

```c
struct PakRecord
```

No docblock yet.

Behavior:

- Holds one pak slot record with a present flag and a 104 byte pak status block.

## Functions

None.

---

## Related

- Uses: [sharedplayer](Include--Common--sharedplayer), [types](Include--types)
- Used By: [pak_load](Include--Menu--pak_load), [Source/Engine/session](Source--Engine--session), [note](Source--Menu--Pak--note)
- Related Blobs: none
