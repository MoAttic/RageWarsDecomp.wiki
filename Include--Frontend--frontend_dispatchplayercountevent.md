<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Frontend--frontend_address_symbols) | [Up](Home) | [Next](Include--Frontend--frontend_drawmodelpreview)

# frontend_dispatchplayercountevent

Source: `Include/Frontend/frontend_dispatchplayercountevent.h`

## Data

### struct SettingsScreenState

```c
struct SettingsScreenState
```

The one object g_playerCountScreen points to; the settings screens each read their own fields of it.

Behavior:

- Holds the shared state of the player count and settings screens, the menu head, a text buffer and the counter value, which their event handlers read and change.

## Functions

None.

---

## Related

- Uses: [match_settings](Include--Common--match_settings), [frontend_address_symbols](Include--Frontend--frontend_address_symbols)
- Used By: [playercount](Source--Frontend--playercount)
- Related Blobs: none
