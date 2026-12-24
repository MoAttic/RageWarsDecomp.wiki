<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Source--Ui--Tsmos--TSMOS) | [Up](Home) | [Next](Source--Ui--Tsmos--pakinterface_updatestartgroup)

# initfrontendmenus

Source: `Source/Ui/Tsmos/initfrontendmenus.c`

## Data

None.

## Functions

### InitFrontendMenus

```c
void InitFrontendMenus(void);
```

Starts the frontend so that menu screens can be opened.

Behavior:

- Waits for resource loads, compacts the resource cache, starts the frontend graphics services, frame heaps (0x3000) and screen manager, opens the resource archive and registers the widget classes. Resets the idle timer and timer state, marks the frontend and controller state active, clears the shutdown request and the menu model flag. The DE and EU-X builds also load language strings.

---

## Related

- Uses: [resident_event_handler](Include--Common--resident_event_handler), [runtime_declarations](Include--Common--runtime_declarations), [widget_texture_retention](Include--Common--widget_texture_retention), [teammenu](Include--Menu--teammenu), [types](Include--types), [N64_Eng](Source--Ui--Quag--N64_Eng), [TSMOS](Source--Ui--Tsmos--TSMOS)
- Used By: none
- Related Blobs: none
