<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Camera--fade_and_color_blend_views) | [Up](Home) | [Next](Include--Common--actor_header)

# actor_definition

Source: `Include/Common/actor_definition.h`

## Data

### struct ActorDefinitionHeader

```c
struct ActorDefinitionHeader
```

No docblock yet.

Behavior:

- Common header of an actor definition. Holds the kind, gate, character, selector bytes and flag word.

### struct EffectDefinitionBounds

```c
struct EffectDefinitionBounds
```

No docblock yet.

Behavior:

- Bounded variant of the effect definition. Extends the common actor definition header with two float bound values.

### struct SceneTriggerDefinition

```c
struct SceneTriggerDefinition
```

No docblock yet.

Behavior:

- Definition of a movement trigger. Extends the bounded definition with the radius to enter, to exit and to touch it.

### struct EffectAmount

```c
struct EffectAmount
```

No docblock yet.

Behavior:

- Tail of a powerup definition from its flag word on. Holds the flags, the two bounds and the amount the powerup grants.

## Functions

None.

---

## Related

- Uses: [types](Include--types)
- Used By: [integerstate2c](Include--Common--integerstate2c), [level_actor](Include--Common--level_actor), [multiplayeroptions](Include--Common--multiplayeroptions), [navigation_actor_search_views](Include--Common--navigation_actor_search_views), [player_action_and_pose_views](Include--Common--player_action_and_pose_views), [probe](Include--Common--probe), [shared_particleinstance](Include--Common--shared_particleinstance), [sharedplayer](Include--Common--sharedplayer), [scene_dispatchandrecyclequeuedtriggers](Include--Ovlgame--scene_dispatchandrecyclequeuedtriggers), [player_controller_reset_views](Include--Render--player_controller_reset_views)
- Related Blobs: none
