<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Menu--Items--Batch--batch_symbols) | [Up](Home) | [Next](Include--Menu--Pak--pak_menu_entries)

# cmenuprofile_opentimedplayerdialog

Source: `Include/Menu/Misc/cmenuprofile_opentimedplayerdialog.h`

## Data

### struct Arg1Struct

```c
struct Arg1Struct
```

A live menu as the timed player dialog reads it.

Behavior:

- Tells the timed dialog which player and controller opened it.

### struct Obj1C

```c
struct Obj1C
```

A player record as the player dialog menus read it.

Behavior:

- Gives the player dialog menus the fields they read to open a dialog for a player.

## Functions

None.

---

## Related

- Uses: [aiprofile](Include--Common--aiprofile), [built_menu](Include--Menu--built_menu), [playersettings](Include--Menu--playersettings)
- Used By: [playerstate](Source--Menu--Misc--playerstate), [initial](Source--Multi--initial)
- Related Blobs: none
