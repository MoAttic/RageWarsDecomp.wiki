<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--objb) | [Up](Home) | [Next](Include--Common--os_timer_nodes)

# object_instance_transform_and_render_views

Source: `Include/Common/object_instance_transform_and_render_views.h`

## Data

### struct ActorAnimationResetState

```c
struct ActorAnimationResetState
```

No docblock yet.

Behavior:

- Views an actor and exposes its flags, animation time and the pending and changed animation bytes that a reset clears.

### struct SineTable

```c
struct SineTable
```

No docblock yet.

Behavior:

- Holds a sine lookup table with an entry count and 120 sampled values.

### struct Box70

```c
struct Box70
```

No docblock yet.

Behavior:

- Holds the eight corner points of a bounding box followed by a mask word, 0x70 bytes in total.

### struct ActorPoseBufferState

```c
struct ActorPoseBufferState
```

No docblock yet.

Behavior:

- Views an actor and exposes its current and previous pose matrix buffers, two cleared words and its flags.

### struct ActorModelLoadState

```c
struct ActorModelLoadState
```

No docblock yet.

Behavior:

- Views an actor while its model loads and exposes the model header pointer, a four float rotation and the flags.

### struct Lookup

```c
struct Lookup
```

No docblock yet.

Behavior:

- Holds the draw model and draw shadow switches of an actor lookup entry together with its resource pointer.

### struct TypeEntry

```c
struct TypeEntry
```

No docblock yet.

Behavior:

- Pairs a data pointer with the callback that is invoked for that actor type entry.

### struct TintedPlayerRenderActor

```c
struct TintedPlayerRenderActor
```

No docblock yet.

Behavior:

- Views a player actor drawn with a tint and exposes its render variant, positions, rotation, pose matrices and four blend part blocks.

### struct Actor36

```c
struct Actor36
```

No docblock yet.

Behavior:

- Views an actor and exposes its position, scale, heading, matrix, bounding box, current and previous animation tracks, blend values and update callback.

### struct ActorRenderSettings

```c
struct ActorRenderSettings
```

No docblock yet.

Behavior:

- Holds the options passed with an actor render submission: draw model and shadow switches, the view and the blob shadow offset.

## Functions

None.

---

## Related

- Uses: [level_input](Include--Common--level_input), [localdecoderange](Include--Common--localdecoderange), [material_tree](Include--Common--material_tree), [particle_lighting](Include--Common--particle_lighting), [resident_event_handler](Include--Common--resident_event_handler), [runtime_declarations](Include--Common--runtime_declarations), [sharedplayer](Include--Common--sharedplayer), [small_records](Include--Common--small_records), [vector4f](Include--Common--vector4f), [types](Include--types)
- Used By: [navigation_actor_search_views](Include--Common--navigation_actor_search_views), [runtime_declarations](Include--Common--runtime_declarations), [gobjinst](Source--Engine--Instance--gobjinst)
- Related Blobs: none
