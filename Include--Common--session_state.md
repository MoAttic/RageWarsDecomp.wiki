<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--self) | [Up](Home) | [Next](Include--Common--shared_debugfield)

# session_state

Source: `Include/Common/session_state.h`

## Data

### struct MessageList

```c
struct MessageList
```

The open menus of one owner: an intrusive list of menu nodes and the slot the next menu takes.

Behavior:

- Head of the on-screen menu list, with its link offsets, live node count and list rotation.

### struct RosterEntry

```c
struct RosterEntry
```

Roster record of one player slot, 0x96 bytes apart.

Behavior:

- Session code reads whether the slot is active and which team it plays for.

### struct Settings580

```c
struct Settings580
```

The option bytes and eight player roster at the start of the game settings record.

Behavior:

- Session settings block that holds the trial kind, an allowed flag and a roster of eight player entries.

### struct GameRules

```c
struct GameRules
```

The match clock, limits, scores and frag tag and capture the flag state, laid out as CGameStatus.

Behavior:

- Rules and running match state inside the owning GameSession, including time and score limits, team points, rounds and the human won flag.

### struct GameSessionState

```c
struct GameSessionState
```

The fallback camera message list, the globals up to the game settings and the settings record, as one run of memory.

Behavior:

- Game session record that combines the message list, session settings and match rules at their measured offsets.

## Functions

None.

---

## Related

- Uses: [gameplay_settings](Include--Common--gameplay_settings), [types](Include--types)
- Used By: [game_session](Include--Common--game_session), [gameplay_camera](Include--Common--gameplay_camera), [runtime_declarations](Include--Common--runtime_declarations), [shared_optionsscreen](Include--Common--shared_optionsscreen), [textlayermetrics](Include--Common--textlayermetrics), [player_rules](Include--Game--player_rules), [menu_createmenufromparameters](Include--Menu--menu_createmenufromparameters), [nav](Source--Ai--nav)
- Related Blobs: none
