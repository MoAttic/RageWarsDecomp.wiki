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

Starts the frontend: waits for resource loads, creates the frame heaps and screen manager, opens the resource archive, registers the widget classes and sets the timers and controller state.

Behavior:

- Brings the whole frontend menu system up so that screens can be opened afterwards.

---

## Related

- Uses: [resident_event_handler](Include--Common--resident_event_handler), [runtime_declarations](Include--Common--runtime_declarations), [widget_texture_retention](Include--Common--widget_texture_retention), [teammenu](Include--Menu--teammenu), [types](Include--types), [N64_Eng](Source--Ui--Quag--N64_Eng), [TSMOS](Source--Ui--Tsmos--TSMOS)
- Used By: none
- Related Blobs: none
