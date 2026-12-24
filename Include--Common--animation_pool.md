<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--animation) | [Up](Home) | [Next](Include--Common--animationtriggerdefinition)

# animation_pool

Source: `Include/Common/animation_pool.h`

## Data

### struct EffectDesc

```c
struct EffectDesc
```

No docblock yet.

Behavior:

- Description of a scene effect to spawn. Holds the effect id, position, owner, count, direction, color, scale and variant.

### struct RecordAnimPoolSpawnAnimationObject

```c
struct RecordAnimPoolSpawnAnimationObject
```

No docblock yet.

Behavior:

- Animation object view read when spawning from the animation pool. Exposes a count and an angle at offset 0x1C.

### struct Six

```c
struct Six
```

No docblock yet.

Behavior:

- Record of six consecutive 32 bit integers.

### struct ResourceEntry

```c
struct ResourceEntry
```

No docblock yet.

Behavior:

- Resource table entry holding a span value and an element count as 16 bit fields.

### struct AnimationBlendEntry

```c
struct AnimationBlendEntry
```

No docblock yet.

Behavior:

- Eight byte easing parameters returned for a motion animation segment. Holds the frame count and the start and end values.

## Functions

None.

---

## Related

- Uses: [runtime_declarations](Include--Common--runtime_declarations), [sharedplayer](Include--Common--sharedplayer), [world](Include--Common--world), [types](Include--types)
- Used By: [rangenode](Include--Render--rangenode), [GAState](Source--Engine--Anim--GAState), [gobjinst](Source--Engine--Instance--gobjinst), [animpool](Source--Engine--animpool), [contpad](Source--Engine--contpad)
- Related Blobs: none
