<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Frontend--archivedata) | [Up](Home) | [Next](Include--Frontend--frontend_address_symbols)

# frontend

Source: `Include/Frontend/frontend.h`

## Data

### struct sm_font_char

```c
struct sm_font_char
```

Font records contain a four-byte header and 147 eight-byte glyph records.

Behavior:

- Describes one glyph of a font, where its bitmap data sits and its width, height, physical width and baseline offset for text layout.

### struct GlyphBuffer

```c
struct GlyphBuffer
```

A font glyph table: a header word followed by 147 glyph records.

Behavior:

- Holds the glyph records of a loaded font, which text drawing indexes to find each character's size and bitmap offset.

### struct MenuWidget

```c
struct MenuWidget
```

A menu widget node in the sibling and child tree of a frontend screen.

Behavior:

- Holds a widget's tree links, resource id, kind, flags, bounds, scale, four links, default action, handler and the cell grid used by grid widgets, which screen layout and input code read and update.

### struct StateFlags

```c
struct StateFlags
```

A pair of halfwords holding a state value and its flags.

Behavior:

- Carries a state value with its flag bits for frontend screens that test or set them together.

### struct FrontendTextureTimerEntry

```c
struct FrontendTextureTimerEntry
```

Use record of one cached menu texture or font, holding its id and whether it is retained.

Behavior:

- Lets the resource cache decide when an unused texture or font can be released.

## Functions

None.

---

## Related

- Uses: [channel_set](Include--Common--channel_set), [model_preview_transform](Include--Common--model_preview_transform), [small_records](Include--Common--small_records), [types](Include--types)
- Used By: [archive_chunk_images](Include--Common--archive_chunk_images), [label](Include--Common--label), [listnode](Include--Common--listnode), [match_settings](Include--Common--match_settings), [menu_options_and_results](Include--Common--menu_options_and_results), [menu_screen_setup](Include--Common--menu_screen_setup), [menulistscreen](Include--Common--menulistscreen), [name](Include--Common--name), [numberpadscreen](Include--Common--numberpadscreen), [resultsoptionsscreen](Include--Common--resultsoptionsscreen), [runtime_declarations](Include--Common--runtime_declarations), [selectionscreenstate](Include--Common--selectionscreenstate), [widget_tree](Include--Common--widget_tree), [archivedata](Include--Frontend--archivedata), [frontend_address_symbols](Include--Frontend--frontend_address_symbols), [layout](Include--Frontend--layout), [playmodemenu_state](Include--Frontend--playmodemenu_state), [results_player_panels](Include--Frontend--results_player_panels), [options_types](Include--Menu--options_types), [Source/Ai/player](Source--Ai--player), [insthdr](Source--Engine--Instance--insthdr), [control](Source--Engine--control), [Source/Frontend/player](Source--Frontend--player), [random](Source--Frontend--random), [Source/Menu/join](Source--Menu--join), [optiontransition](Source--Menu--optiontransition), [Source/Ui/Smos/menu](Source--Ui--Smos--menu), [match_reason](Source--Ui--Tsmos--Screens--match_reason), [pakinterfacescreen](Source--Ui--Tsmos--Screens--pakinterfacescreen), [smp_fade](Source--Ui--Tsmos--Smp--smp_fade), [smp_flicker](Source--Ui--Tsmos--Smp--smp_flicker), [smp_frameanim](Source--Ui--Tsmos--Smp--smp_frameanim), [smp_overlay](Source--Ui--Tsmos--Smp--smp_overlay), [tsmos_updatefrontend](Source--Ui--Tsmos--tsmos_updatefrontend), [Source/frontend](Source--frontend)
- Related Blobs: none
