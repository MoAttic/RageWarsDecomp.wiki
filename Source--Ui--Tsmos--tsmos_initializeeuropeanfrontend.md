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

Starts the European frontend: waits for resource loads, creates the frame heaps and screen manager, opens the resource archive, registers the widget classes and sets the timers and controller state.

Behavior:

- Brings the whole frontend menu system up in the European build so that screens can be opened afterwards.

---

## Related

- Uses: [resident_event_handler](Include--Common--resident_event_handler), [runtime_declarations](Include--Common--runtime_declarations), [teammenu](Include--Menu--teammenu), [types](Include--types), [N64_Eng](Source--Ui--Quag--N64_Eng), [TSMOS](Source--Ui--Tsmos--TSMOS)
- Used By: none
- Related Blobs: none
