<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--audio_voice_allocation) | [Up](Home) | [Next](Include--Common--brain)

# box_contact

Source: `Include/Common/box_contact.h`

## Data

### struct BoxContactBone

```c
struct BoxContactBone
```

No docblock yet.

Behavior:

- Stores a fixed point 4x4 bone matrix as a table of integer halves followed by a table of fraction halves.

### struct BoxContactActor

```c
struct BoxContactActor
```

A level actor as the box contact tests receive it.

Behavior:

- The tests read its kind, scale, transform, bone matrices, bounds, part mask and linked actor.

Invariants:

- Starts at the first byte of a LevelActor.

### struct BoxContactTransform

```c
struct BoxContactTransform
```

No docblock yet.

Behavior:

- Describes one collision part of a model with its eight box corners, a sphere radius, node data and the part mask it belongs to.

Invariants:

- The layout is that of ModelBoneRecord.

### struct BoxContactPolygon

```c
struct BoxContactPolygon
```

No docblock yet.

Behavior:

- Records one contact result with its surface type, response, polygon, struck actor and the part transform that was hit.

Invariants:

- The layout is that of the Polygon record inside ActorMotion.

### struct BoxContactPartTable

```c
struct BoxContactPartTable
```

No docblock yet.

Behavior:

- Heads the part list of an animated shape with the byte stride of each part and the part count, followed by the part records.

### struct BoxContactRay

```c
struct BoxContactRay
```

A moving sweep as the box contact tests see it.

Behavior:

- Holds the sweep settings, start, end, direction, bounds and slack, plus the nearest polygon hit found so far.

Invariants:

- The layout is that of ActorMotion up to and including its contact record, which nearest covers.

### struct ContactEffectStyle

```c
struct ContactEffectStyle (typedef __attribute__)
```

No docblock yet.

Behavior:

- Selects the visual effect spawned on contact with a kind, flags, a mode and a red, green and blue tint.

## Functions

None.

---

## Related

- Uses: [ccollisioninfo2_t](Include--Common--ccollisioninfo2_t), [level_actor](Include--Common--level_actor), [sharedplayer](Include--Common--sharedplayer), [types](Include--types)
- Used By: [legacy_collision_actor](Include--Common--legacy_collision_actor), [motion_step](Include--Common--motion_step), [rendersortrecord](Include--Common--rendersortrecord), [instcol_layouts](Include--Engine--Unicol--instcol_layouts), [attack_selectweightedattackbehavior](Include--Game--attack_selectweightedattackbehavior), [contact_effect](Include--System--contact_effect), [engine_data_source](Include--System--engine_data_source), [instcol](Source--Engine--Unicol--instcol)
- Related Blobs: none
