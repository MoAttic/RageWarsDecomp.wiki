<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--menu_ui_providers) | [Up](Home) | [Next](Include--Common--menuselectionmessage)

# menulistscreen

Source: `Include/Common/menulistscreen.h`

## Data

### struct StateMenuUpdateScrollingChoiceScreen

```c
struct StateMenuUpdateScrollingChoiceScreen
```

No docblock yet.

Behavior:

- State of a scrolling choice screen, holding its parent menu, list widget, input delay, target value and seen flag.

### struct MenuMenuCreateTitleButtonScreen

```c
struct MenuMenuCreateTitleButtonScreen
```

No docblock yet.

Behavior:

- State of a title button screen, holding its title and button pointers, flicker item, item count and selection.

### struct MenuStepState

```c
struct MenuStepState
```

No docblock yet.

Behavior:

- State of a menu step, holding the menu pointer, a value, the current item, its label and trailing text.

### struct MenuListScreen

```c
struct MenuListScreen
```

No docblock yet.

Behavior:

- List screen state holding two panels, three list widgets, the current selection and the window pointer.

### struct StateMenuSelectPlayerSettingsEntry

```c
struct StateMenuSelectPlayerSettingsEntry
```

No docblock yet.

Behavior:

- State of the player settings entry screen, holding the pointers to its five list and widget objects.

## Functions

None.

---

## Related

- Uses: [resident_event_handler](Include--Common--resident_event_handler), [runtime_declarations](Include--Common--runtime_declarations), [Include/Frontend/frontend](Include--Frontend--frontend), [types](Include--types)
- Used By: [achieve_advanceresultmodelpreview](Include--Achieve--achieve_advanceresultmodelpreview), [menuselectionmessage](Include--Common--menuselectionmessage), [Source/Frontend/game](Source--Frontend--game), [Source/Frontend/join](Source--Frontend--join), [Source/Frontend/match](Source--Frontend--match), [match_options](Source--Frontend--match_options), [Source/Frontend/results](Source--Frontend--results), [timed_transition](Source--Frontend--timed_transition), [scenariosetupscreen](Source--Ui--Tsmos--Screens--scenariosetupscreen)
- Related Blobs: none
