<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Frontend--player_menu_records) | [Up](Home) | [Next](Include--Frontend--results_layouts)

# playmodemenu_state

Source: `Include/Frontend/playmodemenu_state.h`

## Data

### struct PlayModeMenuState

```c
struct PlayModeMenuState
```

The 28-byte play-mode menu screen record Frontend_InitPlayModeMenu allocates: the menu music slider, the prompt and title widgets, the opening countdown (set to the controller mode), the scroll countdown, and the screen Frontend_ApplyModeChoice goes to.

Behavior:

- Holds the live state of the play mode menu, its widgets and countdowns and the screen the chosen mode leads to.

## Functions

None.

---

## Related

- Uses: [Include/Frontend/frontend](Include--Frontend--frontend), [types](Include--types)
- Used By: [menu_choice](Source--Frontend--menu_choice)
- Related Blobs: none
