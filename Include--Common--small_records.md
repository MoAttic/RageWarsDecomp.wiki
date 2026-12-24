<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--sky_layers) | [Up](Home) | [Next](Include--Common--snapshot_actor)

# small_records

Source: `Include/Common/small_records.h`

## Data

### struct SpawnChoice

```c
struct SpawnChoice
```

No docblock yet.

Behavior:

- Weighted spawn table entry pairing a spawn id with its selection weight.

### struct ListLink

```c
struct ListLink
```

No docblock yet.

Behavior:

- Doubly linked list node holding next and previous pointers.

### struct ResourceManagerState

```c
struct ResourceManagerState
```

No docblock yet.

Behavior:

- Resource manager status with an active flag and an item count.

### struct ScalarPair

```c
struct ScalarPair
```

No docblock yet.

Behavior:

- Pair of floats named first and second.

### struct Polytrak2QuantizationRange

```c
struct Polytrak2QuantizationRange
```

No docblock yet.

Behavior:

- Quantization range for Polytrak2 data holding a raw value, a start float and a delta float.

### struct Vec3Words

```c
struct Vec3Words
```

No docblock yet.

Behavior:

- Three-component vector stored as raw 32-bit words.

### struct IntPair

```c
struct IntPair
```

No docblock yet.

Behavior:

- Pair of integers named first and second, a leaf record that larger records hold by value.

### struct ImageTableEntry

```c
struct ImageTableEntry
```

No docblock yet.

Behavior:

- Image table entry holding a data offset and a four byte tag.

### struct UnitMtx

```c
struct UnitMtx
```

No docblock yet.

Behavior:

- Sixteen-word matrix stored as signed integers.

### struct Block24

```c
struct Block24
```

No docblock yet.

Behavior:

- Opaque 24 byte block stored as six signed words.

### struct FixedPointMatrix

```c
struct FixedPointMatrix
```

No docblock yet.

Behavior:

- Fixed point matrix split into eight upper integer words and eight lower fraction words.

### struct ObjectLinks4_3

```c
struct ObjectLinks4_3
```

No docblock yet.

Behavior:

- Link slot read either as a generic pointer or as a byte pointer.

### struct WordOrFloat

```c
struct WordOrFloat
```

No docblock yet.

Behavior:

- Four byte value read either as a signed word or as a float.

### struct ALFilter_s14

```c
struct ALFilter_s14
```

No docblock yet.

Behavior:

- Audio filter node with a source filter link, command handler, parameter setter, input and output ids and a type.

### struct Triple

```c
struct Triple
```

No docblock yet.

Behavior:

- Integer triple with x, y and z components.

### struct ApproachLocation

```c
struct ApproachLocation
```

No docblock yet.

Behavior:

- Approach target holding a world position and the room it lies in.

### struct ScalarFloat

```c
struct ScalarFloat
```

No docblock yet.

Behavior:

- View of a record whose only field is a single float value.

## Functions

None.

---

## Related

- Uses: [vector](Include--Common--vector), [types](Include--types)
- Used By: [Include/Ai/Devices/Movingai/movingai](Include--Ai--Devices--Movingai--movingai), [Include/Ai/Nav/Patrol/patrol](Include--Ai--Nav--Patrol--patrol), [farthest](Include--Ai--Nav--farthest), [searchnode](Include--Ai--Nav--searchnode), [playerai_playerai](Include--Ai--Playerai--playerai_playerai), [Include/Ai/Weapon/weapon](Include--Ai--Weapon--weapon), [player_updatefragtagselection](Include--Ai--player_updatefragtagselection), [playerai_updatedelayeddamage__player](Include--Ai--playerai_updatedelayeddamage__player), [synth_player_and_voice_records](Include--Audio--synth_player_and_voice_records), [aiprofile](Include--Common--aiprofile), [approachlocation](Include--Common--approachlocation), [audio_effect_chain](Include--Common--audio_effect_chain), [channel_set](Include--Common--channel_set), [effectcontribution](Include--Common--effectcontribution), [listnode](Include--Common--listnode), [model_preview_transform](Include--Common--model_preview_transform), [object_instance_transform_and_render_views](Include--Common--object_instance_transform_and_render_views), [runtime_declarations](Include--Common--runtime_declarations), [shared_particleinstance](Include--Common--shared_particleinstance), [sharedplayer](Include--Common--sharedplayer), [Include/Frontend/frontend](Include--Frontend--frontend), [Include/Game/soundinfo](Include--Game--soundinfo), [player_controller_reset_views](Include--Render--player_controller_reset_views), [polytrak2_decodescalarsamples_data](Include--System--polytrak2_decodescalarsamples_data), [cteamselect](Source--Ai--cteamselect), [player_updateplayercamera](Source--Ai--player_updateplayercamera), [compressed_motion](Source--Engine--Anim--compressed_motion), [audioworld](Source--Engine--Audio--audioworld), [Source/Engine/Cache/cache](Source--Engine--Cache--cache), [events](Source--Engine--events), [Source/Engine/scene](Source--Engine--scene), [onscrn](Source--onscrn)
- Related Blobs: none
