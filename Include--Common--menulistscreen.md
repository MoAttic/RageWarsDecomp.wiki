<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--menu_ui_providers) | [Up](Home) | [Next](Include--Common--menuselectionmessage)

# menulistscreen

Source: `Include/Common/menulistscreen.h`

## Data

### struct StateMenuUpdateScrollingChoiceScreen

```c
struct StateMenuUpdateScrollingChoiceScreen
```

State of the scrolling choice screen, the record g_unlockGatedListScreen points at.

Behavior:

- The screen update MUST scroll the list and leave for the target screen.

### struct MenuMenuCreateTitleButtonScreen

```c
struct MenuMenuCreateTitleButtonScreen
```

State of the title button screen.

Behavior:

- The screen MUST keep its widgets and choice here.

### struct MenuListScreen

```c
struct MenuListScreen
```

State of the alternate player settings screen, the record g_alternatePlayerSettingsScreen points at.

Behavior:

- Selecting and storing a player MUST go through its list and slider widgets.

### struct StateMenuSelectPlayerSettingsEntry

```c
struct StateMenuSelectPlayerSettingsEntry
```

State of the player settings screen, the record g_playerSettingsScreen points at.

Behavior:

- The screen MUST keep its widgets, current player and pending screen change here.

## Functions

None.

---

## Related

- Uses: [resident_event_handler](Include--Common--resident_event_handler), [runtime_declarations](Include--Common--runtime_declarations), [Include/Frontend/frontend](Include--Frontend--frontend), [types](Include--types)
- Used By: [achieve_advanceresultmodelpreview](Include--Achieve--achieve_advanceresultmodelpreview), [menuselectionmessage](Include--Common--menuselectionmessage), [Source/Frontend/game](Source--Frontend--game), [Source/Frontend/join](Source--Frontend--join), [Source/Frontend/match](Source--Frontend--match), [match_options](Source--Frontend--match_options), [Source/Frontend/results](Source--Frontend--results), [timed_transition](Source--Frontend--timed_transition), [scenariosetupscreen](Source--Ui--Tsmos--Screens--scenariosetupscreen)
- Related Blobs: none
