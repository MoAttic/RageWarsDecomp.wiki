<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--shared_debugfield) | [Up](Home) | [Next](Include--Common--shared_menuselection)

# shared_gameslot

Source: `Include/Common/shared_gameslot.h`

## Data

### struct Shared_GameSlot

```c
struct Shared_GameSlot
```

No docblock yet.

Behavior:

- Per-slot player setup that stores the enabled flag, slot index, kind, controller, team, bot skill and escort settings.

### struct SceneVisibilitySettings

```c
struct SceneVisibilitySettings
```

No docblock yet.

Behavior:

- The run of game settings from the scene mask to the local view byte, as the actor visibility scan addresses it.

### struct Shared_Game

```c
struct Shared_Game
```

No docblock yet.

Behavior:

- The 0xCAC-byte game settings record that holds option bytes, unlocked levels, multiplayer rules, eight player slots and match counters.

## Functions

None.

---

## Related

- Uses: [gameplay_settings](Include--Common--gameplay_settings), [rendercounters](Include--Common--rendercounters), [types](Include--types)
- Used By: [menu_ui_providers](Include--Common--menu_ui_providers), [pak_save_text](Include--Common--pak_save_text), [results_text](Include--Common--results_text), [shared_optionsscreen](Include--Common--shared_optionsscreen), [results_setup_text](Include--Frontend--results_setup_text), [instcol](Source--Engine--Unicol--instcol), [geometry](Source--Engine--geometry), [playerstate](Source--Menu--Misc--playerstate), [confirming](Source--Ovlgame--confirming)
- Related Blobs: none
