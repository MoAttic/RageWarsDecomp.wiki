<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Menu--pak_preview_views) | [Up](Home) | [Next](Include--Menu--pak_prompt_lines)

# pak_profile_prompt_views

Source: `Include/Menu/pak_profile_prompt_views.h`

## Data

### struct PakPromptContext

```c
struct PakPromptContext
```

A live pak prompt menu, with its player, pak controller and follow up dialog.

Behavior:

- Gives pak prompt handlers the player, controller and dialog that they act on.

### struct PakNoteBrowserContext

```c
struct PakNoteBrowserContext
```

A live pak note browser menu, with its player and pak controller.

Behavior:

- Gives note browser handlers the player and controller whose notes they list.

### struct PakNoteTextEntry

```c
struct PakNoteTextEntry
```

A menu entry whose text is a table of per language strings.

Behavior:

- Maps an entry to the strings the pak note screens show for it.

### struct MenuPakBeginProfileLoad

```c
struct MenuPakBeginProfileLoad
```

A live pak menu from its first profile load prompt onwards.

Behavior:

- Gives the load handlers the player, controller and dialog of the profile being loaded.

### struct MenuPakConfirmProfileOrDeleteNote

```c
struct MenuPakConfirmProfileOrDeleteNote
```

A live confirm profile or delete note menu.

Behavior:

- Gives the confirmation handlers the player, controller and dialog they act on.

### struct Digits

```c
struct Digits
```

Four decimal digit characters.

Behavior:

- Holds the digits that the pak screens print for a count.

## Functions

None.

---

## Related

- Uses: [sharedplayer](Include--Common--sharedplayer), [vector4f](Include--Common--vector4f), [built_menu](Include--Menu--built_menu), [types](Include--types)
- Used By: [runtime_declarations](Include--Common--runtime_declarations), [prompt](Source--Menu--Pak--prompt), [timer](Source--Menu--Pak--timer)
- Related Blobs: none
