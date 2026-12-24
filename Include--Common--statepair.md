<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--stagepreset) | [Up](Home) | [Next](Include--Common--stream)

# statepair

Source: `Include/Common/statepair.h`

## Data

### struct LinkedCommandEntry

```c
struct LinkedCommandEntry
```

No docblock yet.

Behavior:

- Command list entry with a next link, a kind code and a command byte, as established by command list consumers.

### struct CommandListMenu

```c
struct CommandListMenu
```

No docblock yet.

Behavior:

- Command list menu with a pointer to its first linked command entry and a state word at offset 0x54.

## Functions

None.

---

## Related

- Uses: [selectionscreenstate](Include--Common--selectionscreenstate), [types](Include--types)
- Used By: [resident](Source--Frontend--resident), [optiontransition](Source--Menu--optiontransition), [N64_Eng](Source--Ui--Quag--N64_Eng), [match_reason](Source--Ui--Tsmos--Screens--match_reason), [smp_list](Source--Ui--Tsmos--Smp--smp_list), [TSMOS](Source--Ui--Tsmos--TSMOS), [tsmos_settimerstate](Source--Ui--Tsmos--tsmos_settimerstate), [Source/menu](Source--menu)
- Related Blobs: none
