<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--ctx) | [Up](Home) | [Next](Include--Common--effect_slot_pool)

# display

Source: `Include/Common/display.h`

## Data

### struct Frame

```c
struct Frame
```

No docblock yet.

Behavior:

- Represents one 0x140-byte frame of the three-frame display ring, with its RSP tasks, completion message, color image and display lists.

### struct Display

```c
struct Display
```

No docblock yet.

Behavior:

- Holds the ring of three display frames at the start of the game session, plus a pointer to the current frame.

## Functions

None.

---

## Related

- Uses: [runtime_declarations](Include--Common--runtime_declarations), [vector](Include--Common--vector), [types](Include--types)
- Used By: [game_session](Include--Common--game_session), [Source/Engine/session](Source--Engine--session)
- Related Blobs: none
