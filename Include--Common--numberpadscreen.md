<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--note_state) | [Up](Home) | [Next](Include--Common--obj)

# numberpadscreen

Source: `Include/Common/numberpadscreen.h`

## Data

### struct Meter

```c
struct Meter
```

A menu fade meter and the widget that draws it.

Behavior:

- Each step MUST move the amount toward its end.

### struct NumberPadScreen

```c
struct NumberPadScreen
```

The extra options screen with its option lists and number pad.

Behavior:

- The screen MUST apply a code only once all digits are entered.

## Functions

None.

---

## Related

- Uses: [runtime_declarations](Include--Common--runtime_declarations), [sharedplayer](Include--Common--sharedplayer), [Include/Frontend/frontend](Include--Frontend--frontend), [types](Include--types)
- Used By: [menu_advancefademeter](Include--Menu--menu_advancefademeter), [teammenu](Include--Menu--teammenu), [extraoptions](Source--Menu--extraoptions), [extra_options_menu](Source--extra_options_menu)
- Related Blobs: none
