<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Menu--menu_box) | [Up](Home) | [Next](Include--Menu--menu_item_views)

# menu_createmenufromparameters

Source: `Include/Menu/menu_createmenufromparameters.h`

## Data

### struct Field

```c
struct Field
```

A live menu entry whose text is chosen from a text slot.

Behavior:

- Gives label callbacks the text slot and the selected choice of the entry.

Invariants:

- The layout is that of the head of MenuBuildEntry.

## Functions

None.

---

## Related

- Uses: [session_state](Include--Common--session_state)
- Used By: [volume](Source--Engine--volume), [Source/Menu/Items/character](Source--Menu--Items--character), [Source/Menu/Items/game](Source--Menu--Items--game), [Source/Menu/Items/player](Source--Menu--Items--player), [playerstate](Source--Menu--Misc--playerstate), [button](Source--Menu--Pak--button), [profile](Source--Menu--Pak--profile), [snapshot](Source--Menu--Pak--snapshot), [status](Source--Menu--Pak--status), [encoded](Source--Menu--encoded), [Source/Menu/pak](Source--Menu--pak), [paktext](Source--Menu--paktext), [setup](Source--Multi--setup)
- Related Blobs: none
