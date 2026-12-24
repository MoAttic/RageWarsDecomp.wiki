<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--multiplayeroptions) | [Up](Home) | [Next](Include--Common--navigation_actor_search_views)

# name

Source: `Include/Common/name.h`

## Data

### struct Name

```c
struct Name
```

No docblock yet.

Behavior:

- Holds one saved name entry with two flag bytes, a 20 byte code string and the display text.

### struct PakDisplayName

```c
struct PakDisplayName
```

No docblock yet.

Behavior:

- Holds a pak profile name as a 60 byte text string followed by its short code bytes.

### struct PakNoteText

```c
struct PakNoteText
```

No docblock yet.

Behavior:

- Holds one pak note line of the note list: its label, the note name and its size text.

### struct PakProfilePanelState

```c
struct PakProfilePanelState
```

The pak profile panel of one player: menu state, profile records, note and name lists and the name entry cursor.

Behavior:

- Each player MUST drive only its own panel.

### struct PakMenuLink

```c
struct PakMenuLink
```

No docblock yet.

Behavior:

- Holds one pak transfer link: a player's record slot picked as a copy source and its state.

### struct PakSavePacket

```c
struct PakSavePacket
```

No docblock yet.

Behavior:

- Holds the 0x648 byte save packet: four profile records, the chosen profile and a checksum over the records.

### struct PakMenuController

```c
struct PakMenuController
```

No docblock yet.

Behavior:

- Holds the pak and name-entry menu block in Scene memory that g_pakProfileScreenState points to.

### struct Shared_Item

```c
struct Shared_Item
```

A name entry letter widget: the widget header, three navigation links and the next letter.

Behavior:

- Letters MUST be read from the label child in next link order.

### struct ItemFrontendRelabelSlotRows

```c
struct ItemFrontendRelabelSlotRows
```

One frontend slot row widget and its label child.

Behavior:

- Relabelling MUST change the label text only.

## Functions

None.

---

## Related

- Uses: [weapon_unlock_records](Include--Achieve--weapon_unlock_records), [pak_player_panel](Include--Common--pak_player_panel), [runtime_declarations](Include--Common--runtime_declarations), [sharedplayer](Include--Common--sharedplayer), [Include/Frontend/frontend](Include--Frontend--frontend), [types](Include--types)
- Used By: [archivedata](Include--Frontend--archivedata)
- Related Blobs: none
