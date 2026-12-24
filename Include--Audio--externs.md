<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Anim--collision_ray) | [Up](Home) | [Next](Include--Audio--list_and_channel_views)

# externs

Source: `Include/Audio/externs.h`

## Data

None.

## Functions

### release

```c
static __inline__ void release(struct Voice *slot);
```

Releases a sound slot: marks it active and clears its flag, then when its key differs from the owner's key stops the owner's sound for that slot's sample and marks the slot state -1.

Parameters:

- `slot`: Sound slot to release.

---

## Related

- Uses: [audio_context](Include--Common--audio_context), [runtime_declarations](Include--Common--runtime_declarations), [types](Include--types), [RAXPlayer](Source--Engine--Audio--RAXPlayer)
- Used By: [channel](Source--Engine--Audio--channel)
- Related Blobs: none
