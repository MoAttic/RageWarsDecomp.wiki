<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Source--Ui--Tsmos--tsmos_setidletimer) | [Up](Home) | [Next](Source--Ui--Tsmos--tsmos_updatefrontend)

# tsmos_settimerstate

Source: `Source/Ui/Tsmos/tsmos_settimerstate.c`

## Data

None.

## Functions

### Tsmos_SetTimerState

```c
void Tsmos_SetTimerState(int timerState);
```

Selects the frontend timer state and restarts the transition countdown.

Behavior:

- Writes g_frontendTimerState.state and sets g_frontendTransitionCountdown to 60.

Parameters:

- `timerState`: New state; 1 makes Tsmos_UpdateFrontend run the countdown.

---

## Related

- Uses: [menu_screen_elements](Include--Common--menu_screen_elements), [statepair](Include--Common--statepair), [TSMOS](Source--Ui--Tsmos--TSMOS)
- Used By: none
- Related Blobs: none
