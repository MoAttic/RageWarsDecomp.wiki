<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--actorrec) | [Up](Home) | [Next](Include--Common--ai_behaviour_types)

# actorresourceheader

Source: `Include/Common/actorresourceheader.h`

## Data

### struct IntelligenceHead

```c
struct IntelligenceHead
```

The leading words of an intelligence record, ahead of its type settings.

Behavior:

- The type settings MUST follow at the next word boundary.

### struct ActorBoneTwistState

```c
struct ActorBoneTwistState
```

AI state of an actor, starting at LevelActor::behaviorFlags.

Behavior:

- Impact twist MUST NOT start in mode 60 or while the countdown is 23 or more.

### struct ActorResourceHeader

```c
struct ActorResourceHeader
```

Section zero of a model resource.

Behavior:

- Readers MUST reach the record through section zero of the resource chosen by the actor's resource key.

### struct ModelBoneRecord

```c
struct ModelBoneRecord
```

Node record of model section five.

Behavior:

- Records MUST be indexed with the byte stride stored in the section header.

### struct Scratch

```c
struct Scratch
```

Scratch area for matrix and vector math.

Behavior:

- Callers MAY use any member as a temporary; no value persists between uses.

### struct Camera

```c
struct Camera
```

Draw settings seen by the projected model pass.

Behavior:

- Callers MUST pass the same record that drives the normal model draw.

### struct AnimInfo

```c
struct AnimInfo
```

Prepared animation sample of one model pose.

Behavior:

- The frame fields MUST be prepared before any joint is sampled from this record.

### struct ActorFrameMetadata

```c
struct ActorFrameMetadata
```

Head of model section five: the section header and node zero.

Behavior:

- Render mode MUST be read from the material type of node zero.

### struct CROMInitialOrientation_t

```c
struct CROMInitialOrientation_t
```

Initial pose of one bone.

Behavior:

- Untracked joints MUST take their pose from this record.

### struct CROMEventEntry_t

```c
struct CROMEventEntry_t (typedef CROMEventEntry)
```

Event that an animation triggers at one frame.

Behavior:

- Consumers MUST fire the event only for its frame and a node whose event mask passes.

## Functions

None.

---

## Related

- Uses: [runtime_declarations](Include--Common--runtime_declarations), [sharedplayer](Include--Common--sharedplayer), [vector](Include--Common--vector), [types](Include--types)
- Used By: [breakable_hits](Include--Common--breakable_hits), [obj](Include--Common--obj), [rec](Include--Common--rec), [gobjinst_layouts](Include--Engine--Instance--gobjinst_layouts), [turretai](Source--Ai--Enemies--turretai), [Source/Ai/weapon](Source--Ai--weapon), [weaponai](Source--Ai--weaponai), [camera](Source--Camera--camera), [gobjinst](Source--Engine--Instance--gobjinst), [events](Source--Engine--events)
- Related Blobs: none
