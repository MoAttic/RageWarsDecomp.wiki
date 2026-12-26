<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Menu--bound) | [Up](Home) | [Next](Include--Menu--handle_unlocked_level_selection_body)

# built_menu

Source: `Include/Menu/built_menu.h`

## Data

### struct MenuModelDefinition

```c
struct MenuModelDefinition
```

The 3D model a menu entry draws.

Behavior:

- A menu model MUST be drawn from its kind, model, variant, offset, scale, size and rotation speed.

### struct MenuBuildItem

```c
struct MenuBuildItem
```

One row of a menu definition's item table (0x24 bytes).

Behavior:

- Describes one item to build, its type, position, colour, resource and its update and activate callbacks.

### struct MenuBuildDefinition

```c
struct MenuBuildDefinition
```

The definition a menu is built from: its item table and count, an optional setup callback and its screen position.

Behavior:

- Tells the menu builder which items to create, where the menu sits and which callbacks run at setup, draw and hold.

### struct MenuBuildEntry

```c
struct MenuBuildEntry
```

A live menu entry built from one item (0x28 bytes); `extra` points at its private block.

Behavior:

- Holds the current state of one menu entry, which the menu updates on input and draws each frame.

### struct MenuBlockHead

```c
struct MenuBlockHead
```

The first 0x14 bytes shared by a live menu block and the parameter views of it.

Behavior:

- Callbacks that receive a menu block MUST reach its cursor, placement and entries through these fields.

### struct MenuBuildState

```c
struct MenuBuildState
```

The menu block: this header, then `count` entries, then the private blocks of the entries that need one.

Behavior:

- Holds the whole state of a live menu, its entries, selection, fade, input and draw vertices, which the menu code steps each frame.

## Functions

None.

---

## Related

- Uses: [vector](Include--Common--vector), [types](Include--types)
- Used By: [pak_enter_player_options](Include--Common--pak_enter_player_options), [pak_profile_load](Include--Common--pak_profile_load), [pak_save_text](Include--Common--pak_save_text), [player_item_inventory](Include--Common--player_item_inventory), [runtime_declarations](Include--Common--runtime_declarations), [shared_menuselection](Include--Common--shared_menuselection), [textlayermetrics](Include--Common--textlayermetrics), [cmenuprofile_opentimedplayerdialog](Include--Menu--Misc--cmenuprofile_opentimedplayerdialog), [bound](Include--Menu--bound), [levelselect_types](Include--Menu--levelselect_types), [option_and_text_layer_views](Include--Menu--option_and_text_layer_views), [pak_load](Include--Menu--pak_load), [pak_profile_prompt_views](Include--Menu--pak_profile_prompt_views), [player_settings_text](Include--Menu--player_settings_text), [playersettings](Include--Menu--playersettings), [initial_layouts](Include--Multi--initial_layouts), [volume](Source--Engine--volume), [Source/Menu/Items/character](Source--Menu--Items--character), [Source/Menu/Items/game](Source--Menu--Items--game), [language](Source--Menu--Items--language), [snapshot](Source--Menu--Pak--snapshot), [timer](Source--Menu--Pak--timer), [Source/Menu/option](Source--Menu--option), [paktext](Source--Menu--paktext), [initial](Source--Multi--initial), [confirming](Source--Ovlgame--confirming), [Source/menu](Source--menu)
- Related Blobs: none
