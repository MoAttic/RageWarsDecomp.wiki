<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Ai--Weapon--weapon) | [Up](Home) | [Next](Include--Anim--collision_ray)

# animation_frame

Source: `Include/Anim/animation_frame.h`

## Data

### struct Shared_AnimFrame

```c
struct Shared_AnimFrame
```

Published animation descriptor prefix; callers receive a frame pointer.

Behavior:

- A caller reads the frame kind, duration, texture shifts and material settings at the start of an animation frame.

### struct Shared_AnimInfo

```c
struct Shared_AnimInfo
```

Animation descriptor with its frames.

Behavior:

- A caller learns the frame count, the variation count and the first frame of an animation.

## Functions

None.

---

## Related

- Uses: [types](Include--types)
- Used By: [residentstate](Include--Common--residentstate), [sky](Source--Camera--sky), [particle](Source--Engine--particle)
- Related Blobs: none
