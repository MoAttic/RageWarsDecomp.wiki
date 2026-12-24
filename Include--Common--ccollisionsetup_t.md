<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--ccollisioninfo2_t) | [Up](Home) | [Next](Include--Common--channel_set)

# ccollisionsetup_t

Source: `Include/Common/ccollisionsetup_t.h`

## Data

### struct CCollisionSetup_t

```c
struct CCollisionSetup_t
```

No docblock yet.

Behavior:

- Holds one 40-byte row of a collision setup table, naming the collision info to fill and the values copied into it. A row with a null m_pCollInfo ends the table.

### struct CollisionSlot

```c
struct CollisionSlot
```

No docblock yet.

Behavior:

- Holds one collision info slot of the collision region, made of the collision info and an unread tail word, with slots 0x20 bytes apart.

## Functions

None.

---

## Related

- Uses: [ccollisioninfo2_t](Include--Common--ccollisioninfo2_t), [types](Include--types)
- Used By: none
- Related Blobs: none
