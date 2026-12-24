<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Menu--levelselect_types) | [Up](Home) | [Next](Include--Menu--menu_box)

# menu_advancefademeter

Source: `Include/Menu/menu_advancefademeter.h`

## Data

### struct ObjMenuUpdatePakActionMenu

```c
struct ObjMenuUpdatePakActionMenu
```

Partial view of the pak action menu whose transition cell sits at offset 0x44.

Behavior:

- Lets the fade meter reach the cell that shows the menu transition.

### struct ChoiceMenuState

```c
struct ChoiceMenuState
```

The state of a choice menu with its slider, label flicker, transition cell and timer, and the next screen.

Behavior:

- Tracks a choice menu while its labels flicker and it fades toward the next screen.

## Functions

None.

---

## Related

- Uses: [numberpadscreen](Include--Common--numberpadscreen), [struct_fade_meter_record](Include--Common--struct_fade_meter_record)
- Used By: [Source/Frontend/game](Source--Frontend--game), [menu_choice](Source--Frontend--menu_choice), [playercount](Source--Frontend--playercount), [choice](Source--Menu--choice), [extraoptions](Source--Menu--extraoptions), [Source/Menu/player](Source--Menu--player), [sound](Source--Menu--sound), [title](Source--Menu--title), [unlocklist](Source--Menu--unlocklist)
- Related Blobs: none
