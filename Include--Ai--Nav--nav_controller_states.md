<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Ai--Nav--farthest) | [Up](Home) | [Next](Include--Ai--Nav--Patrol--patrol)

# nav_controller_states

Source: `Include/Ai/Nav/nav_controller_states.h`

## Data

### struct NavControllerStateRecord

```c
struct NavControllerStateRecord
```

One state of the navigation controller.

Behavior:

- A navigation state is entered and updated through its two callbacks and carries its scale, threshold and flags.

### struct NavActorHandlerTable

```c
struct NavActorHandlerTable
```

The navigation handler directory, followed by the head of the controller state table and its first state.

Behavior:

- Each of thirteen navigation states has twenty packed callbacks. The state table names no next table and its head words are zero in ROM.

## Functions

None.

---

## Related

- Uses: [types](Include--types)
- Used By: none
- Related Blobs: none
