<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--channel_set) | [Up](Home) | [Next](Include--Common--cheatcode)

# characterselectionroot

Source: `Include/Common/characterselectionroot.h`

## Data

### struct CharacterScreenCell

```c
struct CharacterScreenCell
```

The id of one cell on the character selection screen, padded to a word.

Behavior:

- Holds the widget id that the selection screen looks up for one cell.

### struct CharacterVariantSelectionEntry

```c
struct CharacterVariantSelectionEntry
```

The character selection screen state viewed at one player stride of 0x4C8 bytes.

Behavior:

- Lets handlers indexed by player read that player's preview model kind, state and model.

### struct CharacterData_t

```c
struct CharacterData_t
```

Preview data of one character slot, with its id, a second value word and per player scale, Y rotation, position and flags.

Behavior:

- Describes how the preview of one character is placed for each player.

## Functions

None.

---

## Related

- Uses: [vector](Include--Common--vector), [types](Include--types)
- Used By: [navigation_actor_search_views](Include--Common--navigation_actor_search_views), [runtime_declarations](Include--Common--runtime_declarations), [shared_particleinstance](Include--Common--shared_particleinstance), [frontend_address_symbols](Include--Frontend--frontend_address_symbols)
- Related Blobs: none
