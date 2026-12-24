<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Weapons--weapon_switch_actions) | [Up](Home) | [Next](Source--achieve)

# collision_records

Source: `Include/World/collision_records.h`

## Data

### struct Block70

```c
struct Block70
```

A 112 byte block of words.

Behavior:

- Snapshot code MUST copy it as a whole.

### struct CollisionSegmentLimit

```c
struct CollisionSegmentLimit
```

Limit record of a collision segment.

Behavior:

- The projection MUST fade the segment by one minus the limit.

## Functions

None.

---

## Related

- Uses: [types](Include--types)
- Used By: [output](Include--Common--output), [snapshot_actor](Include--Common--snapshot_actor), [sky_postscreenmessage](Include--Sched--sky_postscreenmessage)
- Related Blobs: none
