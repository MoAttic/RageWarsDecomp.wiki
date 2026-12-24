<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Source--Menu--Items--game) | [Up](Home) | [Next](Source--Menu--Items--items_preparemenureturneux)

# gameover

Source: `Source/Menu/Items/gameover.c`

## Data

None.

## Functions

### Items_ResetGameOverTimer

```c
void Items_ResetGameOverTimer(MenuBuildState *menuContext);
```

Restarts the game over countdown.

Behavior:

- Sets the game over timer to 120 and clears the pending flag bit on the second menu entry.

Parameters:

- `menuContext`: menu state whose second entry is updated.

---

## Related

- Uses: [shared_gameslot](Include--Common--shared_gameslot), [built_menu](Include--Menu--built_menu)
- Used By: none
- Related Blobs: none
