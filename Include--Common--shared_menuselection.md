<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--shared_gameslot) | [Up](Home) | [Next](Include--Common--shared_optionsscreen)

# shared_menuselection

Source: `Include/Common/shared_menuselection.h`

## Data

### struct Shared_MenuHandle

```c
struct Shared_MenuHandle
```

A live menu that links the owning player to the controller that selects.

Behavior:

- Gives menu handlers the player and the port of the selecting controller.

### struct Shared_MenuInput

```c
struct Shared_MenuInput
```

A live menu as input handlers read it.

Behavior:

- Exposes the controller of the menu to the input tests.

## Functions

None.

---

## Related

- Uses: [runtime_declarations](Include--Common--runtime_declarations), [built_menu](Include--Menu--built_menu), [types](Include--types)
- Used By: [shared_debugfield](Include--Common--shared_debugfield), [handle_unlocked_level_selection_body](Include--Menu--handle_unlocked_level_selection_body)
- Related Blobs: none
