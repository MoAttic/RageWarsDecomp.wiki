<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Source--Ui--Tsmos--tsmos_settimerstate) | [Up](Home) | [Next](Source--Ui--Tsmos--Screens--match_reason)

# tsmos_updatefrontend

Source: `Source/Ui/Tsmos/tsmos_updatefrontend.c`

## Data

None.

## Functions

### Tsmos_UpdateFrontend

```c
void Tsmos_UpdateFrontend(void);
```

Runs one frontend frame: swaps the frame heap, sends the tick event, draws the screen stack, advances timers, starts an attract match after idling on the title screens and shuts down on request.

Behavior:

- Runs one frame of the frontend, drawing the screens and handling the idle attract match and shutdown requests.

### Tsmos_InitFrontendOnce

```c
void Tsmos_InitFrontendOnce(void);
```

Resets the join requests and starts the frontend when it is not yet active.

Behavior:

- Starts the frontend if it is not running yet and clears pending join requests. Calling it again while active changes nothing.

---

## Related

- Uses: [Include/Frontend/frontend](Include--Frontend--frontend), [N64_Eng](Source--Ui--Quag--N64_Eng), [TSMOS](Source--Ui--Tsmos--TSMOS), [Source/menu](Source--menu)
- Used By: none
- Related Blobs: none
