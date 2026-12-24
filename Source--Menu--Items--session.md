<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Source--Menu--Items--scene) | [Up](Home) | [Next](Source--Menu--Level--event)

# session

Source: `Source/Menu/Items/session.c`

## Data

None.

## Functions

### Items_ForwardRulesLock

```c
s32 Items_ForwardRulesLock(void *entry, MenuRules *rules);
```

Applies the locked player placement from a rules row.

Behavior:

- Places the player for the round using the lock value of the rules.

Parameters:

- `entry`: menu entry, not used.
- `rules`: rules whose lock value is applied.

Returns: one.

### Items_HandleSessionOptionPage

```c
s32 Items_HandleSessionOptionPage(void *entry, void **menu);
```

Handles entry into the session option page.

Behavior:

- Resets the match controller state when the reset mode is 1, and otherwise clears the actor state of the menu's player.

Parameters:

- `entry`: menu entry, not used.
- `menu`: menu record whose player state is cleared.

Returns: one.

---

## Related

- Uses: [Source/Engine/session](Source--Engine--session)
- Used By: none
- Related Blobs: none
