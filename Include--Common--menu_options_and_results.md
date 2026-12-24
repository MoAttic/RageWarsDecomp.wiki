<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--menu_model_preview) | [Up](Home) | [Next](Include--Common--menu_screen_elements)

# menu_options_and_results

Source: `Include/Common/menu_options_and_results.h`

## Data

### struct OptionsCommitContext

```c
struct OptionsCommitContext
```

Widgets and state of the options screen.

Behavior:

- Committing MUST copy each widget selection into the game settings.

### struct CompactOptionsCommitContext

```c
struct CompactOptionsCommitContext
```

Widgets of the compact options screen.

Behavior:

- Committing MUST copy each widget selection into the game settings.

### enum MatchEnd

```c
enum MatchEnd
```

Reason a match ended.

Behavior:

- The results screens MUST report the reason that ended the match.

## Functions

None.

---

## Related

- Uses: [resident_event_handler](Include--Common--resident_event_handler), [runtime_declarations](Include--Common--runtime_declarations), [Include/Frontend/frontend](Include--Frontend--frontend), [options_types](Include--Menu--options_types), [types](Include--types)
- Used By: [archivedata](Include--Frontend--archivedata), [frontend_address_symbols](Include--Frontend--frontend_address_symbols)
- Related Blobs: none
