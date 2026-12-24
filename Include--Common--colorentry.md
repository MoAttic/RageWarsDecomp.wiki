<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--cheatcode) | [Up](Home) | [Next](Include--Common--compressed_sequence_and_event_views)

# colorentry

Source: `Include/Common/colorentry.h`

## Data

### struct ColorEntry

```c
struct ColorEntry
```

A fade duration paired with a red, green and blue color.

Behavior:

- The selection transition and its overlay read one entry per state.

### struct AnimationPoseFrame

```c
struct AnimationPoseFrame
```

One 0x38 byte record of section 1 of a platform route.

Behavior:

- Scene_FindNearestRouteFrame picks the record whose position is nearest.

## Functions

None.

---

## Related

- Uses: [sharedplayer](Include--Common--sharedplayer), [world](Include--Common--world), [types](Include--types)
- Used By: [navigation_actor_search_views](Include--Common--navigation_actor_search_views), [runtime_declarations](Include--Common--runtime_declarations), [Source/Engine/scene](Source--Engine--scene)
- Related Blobs: none
