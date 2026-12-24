<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Source--Ovlgame--confirming) | [Up](Home) | [Next](Source--Ovlgame--player)

# dynlight

Source: `Source/Ovlgame/dynlight.c`

## Data

None.

## Functions

### Ovlgame_InitializeDynamicLightPool

```c
void Ovlgame_InitializeDynamicLightPool(struct CGameDynamicLight_t *lightPool);
```

Initializes the active and free lists and puts the eight dynamic lights on the free list with default state.

Behavior:

- All eight dynamic lights start free, disabled and at full fade.

Parameters:

- `lightPool`: Dynamic light pool whose lists and light records are initialized.

---

## Related

- Uses: [ovlgame_initializedynamiclightpool](Include--Ovlgame--ovlgame_initializedynamiclightpool)
- Used By: none
- Related Blobs: none
