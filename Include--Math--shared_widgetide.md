<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Math--input_event) | [Up](Home) | [Next](Include--Menu--bound)

# shared_widgetide

Source: `Include/Math/shared_widgetide.h`

## Data

### struct Shared_WidgetIdE

```c
struct Shared_WidgetIdE
```

Widget id field.

Behavior:

- Widget code reads the id of a widget through this layout.

## Functions

### Menu_FindKindDrawHandler

```c
static inline WidgetCallback Menu_FindKindDrawHandler(s32 id);
```

Looks up the draw handler registered for a widget id among the 64 screen manager handler entries.

Parameters:

- `id`: Widget id to find.

Returns: The draw handler, or 0 when no entry has the id.

---

## Related

- Uses: [menu_screen_elements](Include--Common--menu_screen_elements), [runtime_declarations](Include--Common--runtime_declarations), [types](Include--types)
- Used By: [SM_SMngr](Source--Ui--Smos--SM_SMngr), [smos](Source--Ui--smos)
- Related Blobs: none
