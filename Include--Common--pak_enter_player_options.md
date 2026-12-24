<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--packedmeshmaterial) | [Up](Home) | [Next](Include--Common--pak_menu)

# pak_enter_player_options

Source: `Include/Common/pak_enter_player_options.h`

## Data

### struct ActorPakEnterPlayerOptions

```c
struct ActorPakEnterPlayerOptions
```

No docblock yet.

Behavior:

- Views an actor entering the player options screen and exposes the two option masks at offsets 0x80 and 0xA8.

### struct LocalizedInputState

```c
struct LocalizedInputState
```

No docblock yet.

Behavior:

- Views the input state block and exposes the language byte at offset 0x1809.

## Functions

None.

---

## Related

- Uses: [aiprofile](Include--Common--aiprofile), [types](Include--types)
- Used By: [pak_menu_entries](Include--Menu--Pak--pak_menu_entries), [setup_setupnamespinner](Include--Multi--setup_setupnamespinner)
- Related Blobs: none
