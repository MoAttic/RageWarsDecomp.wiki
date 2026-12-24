<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--manager) | [Up](Home) | [Next](Include--Common--material_tree)

# match_settings

Source: `Include/Common/match_settings.h`

## Data

### struct StateFrontendUpdatePlayerCountScreen

```c
struct StateFrontendUpdatePlayerCountScreen
```

State of the player count screen.

Behavior:

- Head of the player count screen state: the slide-out menu, its widgets and the countdown that leads to the next screen.

### struct ResourceBank

```c
struct ResourceBank
```

Table of resource identifiers.

Behavior:

- Bank of twenty 16-bit resource identifiers.

### struct MatchScoreScreen

```c
struct MatchScoreScreen
```

State of the match score screen.

Behavior:

- Match score screen state with its transition values, embedded model preview, player rows and kill, score and ratio text.

## Functions

None.

---

## Related

- Uses: [runtime_declarations](Include--Common--runtime_declarations), [Include/Frontend/frontend](Include--Frontend--frontend), [types](Include--types), [pakinterfacescreen](Source--Ui--Tsmos--Screens--pakinterfacescreen)
- Used By: [navigation_actor_search_views](Include--Common--navigation_actor_search_views), [runtime_declarations](Include--Common--runtime_declarations), [frontend_address_symbols](Include--Frontend--frontend_address_symbols), [frontend_dispatchplayercountevent](Include--Frontend--frontend_dispatchplayercountevent)
- Related Blobs: none
