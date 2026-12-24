<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Source--Menu--Event--slider) | [Up](Home) | [Next](Source--Menu--Gfx--combine)

# widget

Source: `Source/Menu/Event/widget.c`

## Data

None.

## Functions

### Event_IgnoreWidgetValueUs

```c
s32 Event_IgnoreWidgetValueUs(s32 unusedValue);
```

Widget value hook that discards its argument.

Behavior:

- Reads and writes no state.

Parameters:

- `unusedValue`: Not used.

Returns: Always 0.

### Event_DrawClippedWidgetChildren

```c
void Event_DrawClippedWidgetChildren(void *widget, sm_dldc args);
```

Draws a widget's visible children, narrowing the clip rectangle to its bounds when the widget asks for it.

Behavior:

- Draws nothing when Widget_ComputeWidgetBounds reports the widget not visible. With widget flag 0x200 set, intersects the current clip rectangle with the hit box for the children and restores it afterwards.

Parameters:

- `widget`: Parent widget; MUST NOT be null.
- `args`: Draw context, passed by value; bounds computation updates this copy before the children receive it.

---

## Related

- Uses: [menu_overlay](Include--Common--menu_overlay), [N64_Eng](Source--Ui--Quag--N64_Eng), [Source/menu](Source--menu)
- Used By: none
- Related Blobs: none
