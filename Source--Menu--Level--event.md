<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Source--Menu--Items--session) | [Up](Home) | [Next](Source--Menu--Misc--playerstate)

# event

Source: `Source/Menu/Level/event.c`

## Data

None.

## Functions

### Level_GetScreenEventTable

```c
void *Level_GetScreenEventTable(s32 id);
```

Returns the event handler address for a menu screen id.

Behavior:

- Reads and writes no state.

Parameters:

- `id`: Menu screen id; 1 and 3 to 33 have handlers.

Returns: The address registered for the id, or null for 2 and any value outside 1 to 33.

---

## Related

- Uses: [navigation_graph](Include--Common--navigation_graph), [particle_lighting](Include--Common--particle_lighting), [sharedplayer](Include--Common--sharedplayer), [types](Include--types)
- Used By: none
- Related Blobs: none
