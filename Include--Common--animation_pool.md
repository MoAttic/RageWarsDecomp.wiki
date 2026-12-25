<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--animation) | [Up](Home) | [Next](Include--Common--animationtriggerdefinition)

# animation_pool

Source: `Include/Common/animation_pool.h`

## Data

### struct EffectDesc

```c
struct EffectDesc
```

Description of a scene effect to spawn, laid out as a level actor.

Behavior:

- A spawn reads the model index from kind, the model id from type, the definition, the owner from region, position0, the heading from yaw, the offset from position1 and the extent from scale.

### struct CROMObjectInfo

```c
struct CROMObjectInfo
```

Object information record of an animation object.

Behavior:

- Spawning from the animation pool takes the definition index from variation and the packed size factor from unitScale.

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

Blend parameters of a transition into an animation.

Behavior:

- A nonzero frame count starts a blend that eases between the start and end values.

## Functions

None.

---

## Related

- Uses: [level_actor](Include--Common--level_actor), [runtime_declarations](Include--Common--runtime_declarations), [sharedplayer](Include--Common--sharedplayer), [world](Include--Common--world), [types](Include--types)
- Used By: [rangenode](Include--Render--rangenode), [GAState](Source--Engine--Anim--GAState), [gobjinst](Source--Engine--Instance--gobjinst), [animpool](Source--Engine--animpool), [contpad](Source--Engine--contpad)
- Related Blobs: none
