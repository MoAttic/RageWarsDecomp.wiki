<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--memory_stream_buffer) | [Up](Home) | [Next](Include--Common--menu_model_preview)

# menu_match_globals

Source: `Include/Common/menu_match_globals.h`

## Data

### struct MatchModes

```c
struct MatchModes
```

No docblock yet.

Behavior:

- Match game-mode switches for tag, capture the flag and remote session, which the reaction messages use to pick their text.

### struct MenuMatchGlobals

```c
struct MenuMatchGlobals
```

No docblock yet.

Behavior:

- Resident root of the frontend match state, with the camera list, fallback camera, menu settings, status words and match modes.

## Functions

None.

---

## Related

- Uses: [playerai_playerai](Include--Ai--Playerai--playerai_playerai), [gameplay_camera](Include--Common--gameplay_camera), [rendercounters](Include--Common--rendercounters), [types](Include--types)
- Used By: [game_player_and_menu_state](Include--Common--game_player_and_menu_state), [gameplay_sound_table](Include--Common--gameplay_sound_table), [menu_ui_providers](Include--Common--menu_ui_providers), [resident](Source--Frontend--resident), [optionscene](Source--Menu--optionscene)
- Related Blobs: none
