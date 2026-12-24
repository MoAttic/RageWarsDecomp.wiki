<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Source--Ui--Smos--SM_SMngr) | [Up](Home) | [Next](Source--Ui--Smos--menu)

# SM_Xlate

Source: `Source/Ui/Smos/SM_Xlate.c`

## Data

None.

## Functions

### SmXlate_SwitchScreen

```c
void SmXlate_SwitchScreen(s32 index);
```

Switches the screen manager to the screen with the given owner id: pops back to it when it is on the stack, otherwise pushes it, running the load, ready and focus callbacks and events.

Behavior:

- Makes the screen with the given owner the current one, going back to it if already stacked and loading it on top otherwise.

Parameters:

- `index`: owner id of the target screen.

---

## Related

- Uses: [SM_Xlate_layouts](Include--Ui--Smos--SM_Xlate_layouts), [N64_Eng](Source--Ui--Quag--N64_Eng), [SM_SMngr](Source--Ui--Smos--SM_SMngr)
- Used By: none
- Related Blobs: none
