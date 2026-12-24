<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--pak_menu) | [Up](Home) | [Next](Include--Common--pak_profile_load)

# pak_player_panel

Source: `Include/Common/pak_player_panel.h`

## Data

### struct LinkedProfileOwnerRecord

```c
struct LinkedProfileOwnerRecord
```

A 400 byte saved profile read from the profile's time word on, so it ends with the next profile's name.

Behavior:

- Matches a profile to its owner by id and owner kind, and callers MUST step through records 400 bytes apart.

## Functions

None.

---

## Related

- Uses: [runtime_declarations](Include--Common--runtime_declarations), [sharedplayer](Include--Common--sharedplayer), [types](Include--types)
- Used By: [name](Include--Common--name), [archivedata](Include--Frontend--archivedata)
- Related Blobs: none
