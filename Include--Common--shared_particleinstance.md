<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--shared_optionsscreen) | [Up](Home) | [Next](Include--Common--shared_scratch)

# shared_particleinstance

Source: `Include/Common/shared_particleinstance.h`

## Data

### struct EffectMotion

```c
struct EffectMotion
```

No docblock yet.

Behavior:

- Motion parameters of a particle effect that encode gravity, speed, bounce energy, friction values, acceleration and speed limit as halfwords.

### struct Shared_ParticleColors

```c
struct Shared_ParticleColors
```

No docblock yet.

Behavior:

- Color settings of a particle effect that hold initial and final primitive and environment RGB values and hue, saturation and value randomization.

### struct Shared_ParticleFade

```c
struct Shared_ParticleFade
```

No docblock yet.

Behavior:

- Lifetime and emission settings of a particle effect that hold life range, spawn count, fade in and out, trail segments and spread.

### struct Shared_ParticleSineWave

```c
struct Shared_ParticleSineWave
```

No docblock yet.

Behavior:

- Sine wobble settings of a particle effect that hold random X and Y amplitude, frequency and phase ranges and the fade in frames.

### struct Shared_ParticleScaling

```c
struct Shared_ParticleScaling
```

No docblock yet.

Behavior:

- Scale settings of a particle effect that hold random X, Y and Z scale ranges plus shadow, near and far scale factors.

### struct Shared_ParticleEvents

```c
struct Shared_ParticleEvents
```

No docblock yet.

Behavior:

- Event table of a particle effect with fourteen slots that pair parameters with particle, effect and sound ids.

### struct Shared_ParticleDesc

```c
struct Shared_ParticleDesc
```

No docblock yet.

Behavior:

- ROM descriptor of one particle effect that holds flags, texture, behavior and sound ids and pointers to its events, scaling, motion, colors and fade data.

### struct EffectBlock

```c
struct EffectBlock
```

No docblock yet.

Behavior:

- Variable length block of particle effect descriptors that is preceded by an entry count.

### struct Shared_ParticleInstance

```c
struct Shared_ParticleInstance
```

No docblock yet.

Behavior:

- Base object header of a particle that holds its kind, type, position, region, definition, velocity, motion angles and floor data.

### struct ParticleKindIdEntry

```c
struct ParticleKindIdEntry
```

No docblock yet.

Behavior:

- Table entry that maps a particle kind to its id.

### struct ParticleKindEntrySets

```c
struct ParticleKindEntrySets
```

No docblock yet.

Behavior:

- Pair of three-entry lists of ParticleKindIdEntry pointers that name the first and second particle kind sets.

### struct Shared_Particle

```c
struct Shared_Particle
```

No docblock yet.

Behavior:

- Live particle that holds its instance header, matrices, lighting, descriptor, owner and target links, lifetime, motion, colors and list links.

### struct EffectSystem

```c
struct EffectSystem
```

No docblock yet.

Behavior:

- Particle system that owns 128 particles together with the free list, the group list and three active lists.

### enum ParticleAlignment

```c
enum ParticleAlignment
```

No docblock yet.

### struct SteeringSound

```c
struct SteeringSound
```

No docblock yet.

Behavior:

- Sound view used by particle steering that holds a handle and an id.

## Functions

None.

---

## Related

- Uses: [actor_definition](Include--Common--actor_definition), [ccollisioninfo2_t](Include--Common--ccollisioninfo2_t), [characterselectionroot](Include--Common--characterselectionroot), [particle_lighting](Include--Common--particle_lighting), [resident_event_handler](Include--Common--resident_event_handler), [sharedplayer](Include--Common--sharedplayer), [small_records](Include--Common--small_records), [vector4f](Include--Common--vector4f), [types](Include--types)
- Used By: [runtime_declarations](Include--Common--runtime_declarations), [world](Include--Common--world), [Source/Data/Overlays/Weaponslot/constants](Source--Data--Overlays--Weaponslot--constants), [gobjinst](Source--Engine--Instance--gobjinst), [simpinst](Source--Engine--Instance--simpinst), [instcol](Source--Engine--Unicol--instcol), [particle](Source--Engine--particle)
- Related Blobs: none
