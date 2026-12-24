<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Menu--handle_unlocked_level_selection_body) | [Up](Home) | [Next](Include--Menu--levelselect_types)

# image_and_display_command_views

Source: `Include/Menu/image_and_display_command_views.h`

## Data

### struct Command

```c
struct Command
```

One display list command of two words.

Behavior:

- Holds a single graphics command that menu code writes into a display list.

### struct Vtx10

```c
struct Vtx10
```

A 16 byte display list vertex, read either with a colour or with a normal.

Behavior:

- Holds one vertex of a menu model in the form the display list loads.

## Functions

None.

---

## Related

- Uses: [runtime_declarations](Include--Common--runtime_declarations), [types](Include--types)
- Used By: [combine](Source--Menu--Gfx--combine), [Source/Menu/Gfx/image](Source--Menu--Gfx--image)
- Related Blobs: none
