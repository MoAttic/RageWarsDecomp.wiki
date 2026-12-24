<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Frontend--frontend) | [Up](Home) | [Next](Include--Frontend--frontend_dispatchplayercountevent)

# frontend_address_symbols

Source: `Include/Frontend/frontend_address_symbols.h`

## Data

### struct RewardBudgetRow

```c
struct RewardBudgetRow
```

Score thresholds for one rank, indexed by the number of active entries minus one.

Behavior:

- Gives the results screen the five score thresholds of a rank, so it can tell which reward a player's score reaches.

### struct EncodedCheatText

```c
struct EncodedCheatText
```

An encoded cheat text block of three header words and 168 bytes of encoded text.

Behavior:

- Holds the encoded cheat code text that the options screen decodes and shows, one block per region build.

### struct TextEntry

```c
struct TextEntry
```

A text table entry pairing an id with its string list.

Behavior:

- Maps a text id to the strings shown for it, which menu screens look up by id.

## Functions

None.

---

## Related

- Uses: [archive_chunk_images](Include--Common--archive_chunk_images), [characterselectionroot](Include--Common--characterselectionroot), [format](Include--Common--format), [frontend_video_mode](Include--Common--frontend_video_mode), [legacy_collision_actor](Include--Common--legacy_collision_actor), [match_settings](Include--Common--match_settings), [menu_model_preview](Include--Common--menu_model_preview), [menu_options_and_results](Include--Common--menu_options_and_results), [menu_screen_setup](Include--Common--menu_screen_setup), [osviscale](Include--Common--osviscale), [resident_event_handler](Include--Common--resident_event_handler), [runtime_declarations](Include--Common--runtime_declarations), [vector](Include--Common--vector), [widget_tree](Include--Common--widget_tree), [character_preview](Include--Data--CharacterPreview--character_preview), [Include/Frontend/frontend](Include--Frontend--frontend), [join_player_names](Include--Frontend--join_player_names), [player_menu_records](Include--Frontend--player_menu_records), [screen](Include--Frontend--screen), [frontend_symbols](Include--frontend_symbols), [gobjinst](Source--Engine--Instance--gobjinst), [lighting](Source--Engine--lighting)
- Used By: [runtime_declarations](Include--Common--runtime_declarations), [frontend_dispatchplayercountevent](Include--Frontend--frontend_dispatchplayercountevent), [Source/Engine/scene](Source--Engine--scene), [Source/Engine/session](Source--Engine--session), [node_resource_and_collision_link_data](Source--Frontend--Node--node_resource_and_collision_link_data), [stats](Source--Frontend--stats)
- Related Blobs: none
