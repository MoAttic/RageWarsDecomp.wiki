<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--session_state) | [Up](Home) | [Next](Include--Common--shared_gameslot)

# shared_debugfield

Source: `Include/Common/shared_debugfield.h`

## Data

### struct Shared_DebugField

```c
struct Shared_DebugField
```

Debug menu field descriptor: name, value type, limits, step, scale and a getter returning the value pointer.

Behavior:

- The debug menu MUST step and format the value it describes through these fields.

### struct Shared_DebugWidget

```c
struct Shared_DebugWidget
```

A menu entry that holds a debug field descriptor or a text table.

Behavior:

- Gives label rows the descriptor or text table they show.

## Functions

None.

---

## Related

- Uses: [shared_menuselection](Include--Common--shared_menuselection), [types](Include--types)
- Used By: [weapon_switch_actions](Include--Weapons--weapon_switch_actions), [playerai](Source--Ai--playerai)
- Related Blobs: none
