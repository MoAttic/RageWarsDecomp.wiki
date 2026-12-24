<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Source--Ui--Smos--Controller--math_controller_events) | [Up](Home) | [Next](Source--Ui--Tsmos--initfrontendmenus)

# TSMOS

Source: `Include/Ui/Tsmos/TSMOS.h`, `Source/Ui/Tsmos/TSMOS.c`

## Data

### struct StatePair

```c
struct StatePair
```

A pair of frontend state words.

Behavior:

- Groups two related frontend state values so they are stored and passed together.

## Functions

### Tsmos_RequestFrontendShutdown

```c
void Tsmos_RequestFrontendShutdown(void);
```

Requests the frontend to shut down at the next update.

Behavior:

- Asks the frontend to close down on its next update instead of stopping it immediately.

### Tsmos_ScaleCurrentScreen

```c
void Tsmos_ScaleCurrentScreen(void);
```

Scales the widget tree of the current screen when the frontend video mode is 1.

Behavior:

- Resizes the widgets of the current screen to the active frontend video mode.

---

## Related

- Uses: [record](Include--Common--record), [statepair](Include--Common--statepair), [types](Include--types)
- Used By: [timed](Source--Frontend--timed), [initfrontendmenus](Source--Ui--Tsmos--initfrontendmenus), [tsmos_initializeeuropeanfrontend](Source--Ui--Tsmos--tsmos_initializeeuropeanfrontend), [tsmos_setidletimer](Source--Ui--Tsmos--tsmos_setidletimer), [tsmos_settimerstate](Source--Ui--Tsmos--tsmos_settimerstate), [tsmos_updatefrontend](Source--Ui--Tsmos--tsmos_updatefrontend), [Source/frontend](Source--frontend), [Source/menu](Source--menu)
- Related Blobs: none
