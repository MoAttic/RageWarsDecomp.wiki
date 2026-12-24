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

Requests that the frontend shut down at the end of its next update.

Behavior:

- Sets g_frontendShutdownState.x to 1; Tsmos_UpdateFrontend acts on it.

### Tsmos_ScaleCurrentScreen

```c
void Tsmos_ScaleCurrentScreen(void);
```

Applies the frontend widget scale to the current screen in video mode 1.

Behavior:

- When g_frontendCurrentVideoModeIndex is 1, calls Tsmos_ScaleWidgetTree on the current screen's widget tree; otherwise does nothing.

---

## Related

- Uses: [record](Include--Common--record), [statepair](Include--Common--statepair), [types](Include--types)
- Used By: [timed](Source--Frontend--timed), [initfrontendmenus](Source--Ui--Tsmos--initfrontendmenus), [tsmos_initializeeuropeanfrontend](Source--Ui--Tsmos--tsmos_initializeeuropeanfrontend), [tsmos_setidletimer](Source--Ui--Tsmos--tsmos_setidletimer), [tsmos_settimerstate](Source--Ui--Tsmos--tsmos_settimerstate), [tsmos_updatefrontend](Source--Ui--Tsmos--tsmos_updatefrontend), [Source/frontend](Source--frontend), [Source/menu](Source--menu)
- Related Blobs: none
