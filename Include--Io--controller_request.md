<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Gfx--player_updatefragtagselection_data) | [Up](Home) | [Next](Include--Io--debug_memory)

# controller_request

Source: `Include/Io/controller_request.h`

## Data

### struct ControllerRequest

```c
struct ControllerRequest
```

Queue protocol used by the controller filesystem wrappers.

Behavior:

- A controller file request carries its command, arguments and the queue that receives the reply.

### struct ControllerResponse

```c
struct ControllerResponse
```

Reply of a controller request.

Behavior:

- A controller reply is read as a message pointer or as a status code.

## Functions

None.

---

## Related

- Uses: [resident_event_handler](Include--Common--resident_event_handler), [runtime_declarations](Include--Common--runtime_declarations), [types](Include--types)
- Used By: none
- Related Blobs: none
