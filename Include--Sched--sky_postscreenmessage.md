<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Scene--simple_instance_record) | [Up](Home) | [Next](Include--System--contact_effect)

# sky_postscreenmessage

Source: `Include/Sched/sky_postscreenmessage.h`

## Data

### struct Rotor

```c
struct Rotor
```

Rotor fields of a sky layer.

Behavior:

- Sky code reads the descriptor, mask, angles, throttle, phase, speed and trim through this layout.

### struct Reusable

```c
struct Reusable
```

Reusable object with its counters.

Behavior:

- Sky code reads the collision counter and the reserved words through this layout.

### struct BlockVirtualFreeVirtualRegion

```c
struct BlockVirtualFreeVirtualRegion
```

Request to free a virtual region.

Behavior:

- The pager reads the type, value and data of the request from this record.

### struct PagerState

```c
struct PagerState
```

State of the resource pager.

Behavior:

- The pager keeps its counters, queues, thread stacks, slots, channels, page list and regions in this record.

### struct Block10

```c
struct Block10
```

Pager operation request.

Behavior:

- The pager reads the operation, source address, region and completion queue from this record.

### struct AnimationInfo

```c
struct AnimationInfo
```

Frame count and frames of an animation.

Behavior:

- Animation code reads the frame count and the frames through this layout.

## Functions

None.

---

## Related

- Uses: [gameplay_camera](Include--Common--gameplay_camera), [sky_layers](Include--Common--sky_layers), [virtual_pager](Include--Common--virtual_pager)
- Used By: [output](Include--Common--output), [gsky](Source--Camera--gsky), [collide](Source--Engine--Unicol--collide), [vhandler](Source--Engine--Virtual--vhandler), [sched](Source--Engine--sched)
- Related Blobs: none
