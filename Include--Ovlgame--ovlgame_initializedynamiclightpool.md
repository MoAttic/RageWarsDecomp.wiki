<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Ovlgame--menu_handlesessionoptionpage) | [Up](Home) | [Next](Include--Ovlgame--ovlgame_initializeplayerpool)

# ovlgame_initializedynamiclightpool

Source: `Include/Ovlgame/ovlgame_initializedynamiclightpool.h`

## Data

### struct CGameDynamicLight_t

```c
struct CGameDynamicLight_t
```

The dynamic-light pool: the active list, the free list holding all eight records, and the records.

Behavior:

- The dynamic lights are kept in an active list, a free list and eight light records.

## Functions

None.

---

## Related

- Uses: [objb](Include--Common--objb), [types](Include--types)
- Used By: [world](Include--Common--world), [dynlight](Source--Ovlgame--dynlight)
- Related Blobs: none
