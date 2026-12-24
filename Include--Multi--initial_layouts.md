<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Menu--Pak--snapshot_payload) | [Up](Home) | [Next](Include--Multi--player_slots)

# initial_layouts

Source: `Include/Multi/initial_layouts.h`

## Data

### struct FlagOwnerMultiResetPlayerGameOverTimer

```c
struct FlagOwnerMultiResetPlayerGameOverTimer
```

Owner whose flags the game over timer reset changes.

Behavior:

- The timer reset clears a flag bit of the owner through this layout.

### struct HolderMultiResetPlayerGameOverTimer

```c
struct HolderMultiResetPlayerGameOverTimer
```

Holder of the game over timer owner.

Behavior:

- The timer reset reaches its owner through this layout.

## Functions

None.

---

## Related

- Uses: [types](Include--types)
- Used By: [initial](Source--Multi--initial)
- Related Blobs: none
