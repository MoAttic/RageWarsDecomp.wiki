<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--data_overlay_sn_records) | [Up](Home) | [Next](Include--pickup_layouts)

# frontend_symbols

Source: `Include/frontend_symbols.h`

## Data

### struct CollisionInfoSlot

```c
struct CollisionInfoSlot
```

One 32-byte collision slot: the 28-byte collision response followed by 4 bytes the setup table never reads.

Behavior:

- The setup table keeps each collision response in a 32 byte slot, and the last four bytes are never read.

## Functions

None.

---

## Related

- Uses: [ccollisioninfo2_t](Include--Common--ccollisioninfo2_t), [types](Include--types), [gobjinst](Source--Engine--Instance--gobjinst), [lighting](Source--Engine--lighting)
- Used By: [frontend_address_symbols](Include--Frontend--frontend_address_symbols), [frontend_encoded_words](Source--Data--frontend_encoded_words), [frontend_stale_tag_text](Source--Data--frontend_stale_tag_text)
- Related Blobs: none
