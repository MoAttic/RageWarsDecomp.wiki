<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--self) | [Up](Home) | [Next](Include--Common--shared_debugfield)

# session_state

Source: `Include/Common/session_state.h`

## Data

### struct MessageList

```c
struct MessageList
```

No docblock yet.

Behavior:

- Head of the on-screen message list that stores the first menu node, a flag and the list rotation.

### struct RosterEntry

```c
struct RosterEntry
```

No docblock yet.

Behavior:

- Roster record of one player slot that exposes the active flag at offset 0x78 and the team byte at offset 0x92.

### struct Settings580

```c
struct Settings580
```

No docblock yet.

Behavior:

- Session settings block that holds the trial kind, an allowed flag and a roster of eight player entries.

### struct GameRules

```c
struct GameRules
```

No docblock yet.

Behavior:

- Rules and running match state inside the owning GameSession, including time and score limits, team points, rounds and the human won flag.

### struct GameSessionState

```c
struct GameSessionState
```

No docblock yet.

Behavior:

- Game session record that combines the message list, session settings and match rules at their measured offsets.

## Functions

None.

---

## Related

- Uses: [types](Include--types)
- Used By: [game_session](Include--Common--game_session), [gameplay_camera](Include--Common--gameplay_camera), [runtime_declarations](Include--Common--runtime_declarations), [shared_optionsscreen](Include--Common--shared_optionsscreen), [textlayermetrics](Include--Common--textlayermetrics), [player_rules](Include--Game--player_rules), [menu_createmenufromparameters](Include--Menu--menu_createmenufromparameters), [nav](Source--Ai--nav)
- Related Blobs: none
