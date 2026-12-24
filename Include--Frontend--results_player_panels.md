<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Frontend--results_layouts) | [Up](Home) | [Next](Include--Frontend--results_setup_text)

# results_player_panels

Source: `Include/Frontend/results_player_panels.h`

## Data

### struct ResultsPlayerPanel

```c
struct ResultsPlayerPanel
```

One player's panel on the equipment and results screen, with its preview transform, state, selection, values and item widget.

Behavior:

- Holds what one player sees and has chosen on the equipment screen, which the screen updates and draws once per player.

### struct FourPlayerResultsScreen

```c
struct FourPlayerResultsScreen
```

The four player equipment and results screen, with four player panels, the shared arrows and state, and four badge models.

Behavior:

- Runs the equipment and results screen for up to four players at once, which the frontend creates and steps through its states.

## Functions

None.

---

## Related

- Uses: [label](Include--Common--label), [menu_overlay](Include--Common--menu_overlay), [resident_event_handler](Include--Common--resident_event_handler), [Include/Frontend/frontend](Include--Frontend--frontend), [types](Include--types)
- Used By: [archivedata](Include--Frontend--archivedata), [menuimage](Source--Frontend--menuimage)
- Related Blobs: none
