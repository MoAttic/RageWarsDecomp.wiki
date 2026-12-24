<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Source--Ui--Tsmos--tsmos_scalewidgettree) | [Up](Home) | [Next](Source--Ui--Tsmos--tsmos_settimerstate)

# tsmos_setidletimer

Source: `Source/Ui/Tsmos/tsmos_setidletimer.c`

## Data

None.

## Functions

### Tsmos_SetIdleTimer

```c
void Tsmos_SetIdleTimer(f32 value);
```

Stores the idle timer value and clears the game session transition time.

Behavior:

- Sets the idle timer that decides when the attract sequence starts, and restarts the session transition time.

Parameters:

- `value`: idle timer value.

---

## Related

- Uses: [game_session](Include--Common--game_session), [TSMOS](Source--Ui--Tsmos--TSMOS)
- Used By: none
- Related Blobs: none
