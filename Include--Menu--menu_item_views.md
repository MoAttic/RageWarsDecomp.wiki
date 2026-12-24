<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Menu--menu_createmenufromparameters) | [Up](Home) | [Next](Include--Menu--option_and_text_layer_views)

# menu_item_views

Source: `Include/Menu/menu_item_views.h`

## Data

### struct WidgetDescriptor

```c
struct WidgetDescriptor
```

Descriptor of a widget's type, flags, position, colour and value.

Behavior:

- Describes how a menu item widget should look when the menu creates it, which each created item keeps a pointer to.

### struct CMenuItem_t

```c
struct CMenuItem_t
```

One menu item with its id, type, flags, position, colour, value, widget descriptor, index, extra data and owning menu.

Behavior:

- Represents a single entry of a menu that the menu code creates, updates on input and draws.

### struct ListPakClearMenuItemList

```c
struct ListPakClearMenuItemList
```

Head of the list of menu items the pak clear screen shows.

Behavior:

- Gives the pak clear screen the first item of its list.

## Functions

None.

---

## Related

- Uses: [runtime_declarations](Include--Common--runtime_declarations), [types](Include--types)
- Used By: [game_and_player_options](Include--Menu--Items--game_and_player_options), [encoded](Source--Menu--encoded), [track](Source--Menu--track), [track_angles](Source--Menu--track_angles), [setup](Source--Multi--setup), [pakinterfacescreen](Source--Ui--Tsmos--Screens--pakinterfacescreen)
- Related Blobs: none
