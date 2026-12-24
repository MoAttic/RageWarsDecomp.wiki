<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--objb) | [Up](Home) | [Next](Include--Common--os_timer_nodes)

# object_instance_transform_and_render_views

Source: `Include/Common/object_instance_transform_and_render_views.h`

## Data

### struct SineTable

```c
struct SineTable
```

Sine lookup table.

Behavior:

- Samples MUST be indexed modulo the table size.

### struct ActorModelLoadState

```c
struct ActorModelLoadState
```

Actor whose ground rotation is updated after its model loads.

Behavior:

- The ground polygon MUST be set before the rotation follows it.

### struct Lookup

```c
struct Lookup
```

Model draw settings.

Behavior:

- The model MUST be drawn only when drawModel is nonzero.

### struct TypeEntry

```c
struct TypeEntry
```

Operations of one actor type.

Behavior:

- The callback MUST be checked for null before it is called.

### struct TintedPlayerRenderActor

```c
struct TintedPlayerRenderActor
```

Player actor drawn with a tint.

Behavior:

- Lighting MUST be selected by the current lighting buffer index.

### struct ActorRenderSettings

```c
struct ActorRenderSettings
```

Options passed with an actor render submission.

Behavior:

- Each switch MUST be tested before its part is drawn.

## Functions

None.

---

## Related

- Uses: [level_actor](Include--Common--level_actor), [level_input](Include--Common--level_input), [localdecoderange](Include--Common--localdecoderange), [material_tree](Include--Common--material_tree), [particle_lighting](Include--Common--particle_lighting), [resident_event_handler](Include--Common--resident_event_handler), [runtime_declarations](Include--Common--runtime_declarations), [sharedplayer](Include--Common--sharedplayer), [small_records](Include--Common--small_records), [vector4f](Include--Common--vector4f), [types](Include--types)
- Used By: [navigation_actor_search_views](Include--Common--navigation_actor_search_views), [runtime_declarations](Include--Common--runtime_declarations), [gobjinst](Source--Engine--Instance--gobjinst)
- Related Blobs: none
