<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Source--Ui--Tsmos--tsmos_activatecontrollerstate) | [Up](Home) | [Next](Source--Ui--Tsmos--tsmos_scalewidgettree)

# tsmos_initializeeuropeanfrontend

Source: `Source/Ui/Tsmos/tsmos_initializeeuropeanfrontend.c`

## Data

None.

## Functions

### Tsmos_InitializeEuropeanFrontend

```c
void Tsmos_InitializeEuropeanFrontend(void);
```

Starts the frontend in the EU build so that menu screens can be opened.

Behavior:

- Waits for resource loads, compacts the resource cache, starts the frontend graphics services, frame heaps (0x3000) and screen manager, opens the resource archive and registers the widget classes. Resets the idle timer and timer state, marks the frontend and controller state active, clears the shutdown request and the menu model flag.

---

## Related

- Uses: [resident_event_handler](Include--Common--resident_event_handler), [runtime_declarations](Include--Common--runtime_declarations), [teammenu](Include--Menu--teammenu), [types](Include--types), [N64_Eng](Source--Ui--Quag--N64_Eng), [TSMOS](Source--Ui--Tsmos--TSMOS)
- Used By: none
- Related Blobs: none
