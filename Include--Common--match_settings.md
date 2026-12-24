<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--manager) | [Up](Home) | [Next](Include--Common--material_tree)

# match_settings

Source: `Include/Common/match_settings.h`

## Data

### struct Shared_Rec3

```c
struct Shared_Rec3
```

No docblock yet.

Behavior:

- Per-player record exposing an active flag at offset 0x91 and the player's rank byte.

### struct StateFrontendUpdatePlayerCountScreen

```c
struct StateFrontendUpdatePlayerCountScreen
```

No docblock yet.

Behavior:

- State of the player count screen, holding its parent menu, option list widget, input delay and target value.

### struct ResourceBank

```c
struct ResourceBank
```

No docblock yet.

Behavior:

- Bank of twenty 16-bit resource identifiers.

### struct MatchScoreScreen

```c
struct MatchScoreScreen
```

No docblock yet.

Behavior:

- Match score screen state with its transition values, embedded model preview, player rows and kill, score and ratio text.

## Functions

None.

---

## Related

- Uses: [active](Include--Common--active), [runtime_declarations](Include--Common--runtime_declarations), [Include/Frontend/frontend](Include--Frontend--frontend), [types](Include--types), [pakinterfacescreen](Source--Ui--Tsmos--Screens--pakinterfacescreen)
- Used By: [navigation_actor_search_views](Include--Common--navigation_actor_search_views), [runtime_declarations](Include--Common--runtime_declarations), [frontend_address_symbols](Include--Frontend--frontend_address_symbols), [frontend_dispatchplayercountevent](Include--Frontend--frontend_dispatchplayercountevent)
- Related Blobs: none
