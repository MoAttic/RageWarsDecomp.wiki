<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--heap_arena) | [Up](Home) | [Next](Include--Common--integerstate2c)

# hud_effects

Source: `Include/Common/hud_effects.h`

## Data

### struct MarkerItemMenuRestoreBootMemory

```c
struct MarkerItemMenuRestoreBootMemory
```

No docblock yet.

Behavior:

- Fifteen character text buffer holding the marker item menu text kept for the boot memory restore.

### struct EffectList

```c
struct EffectList
```

No docblock yet.

Behavior:

- Effect list header of 12 bytes holding head and tail pointers and an entry count, unlike the intrusive list.

### struct EffectPool

```c
struct EffectPool
```

No docblock yet.

Behavior:

- Effect pool made of a free list and a used list of effect entries.

### struct COverlay

```c
struct COverlay
```

No docblock yet.

Behavior:

- On screen overlay widget with a script, state, wait counter, position, target, velocity, acceleration, rate and alpha.

### struct Bar

```c
struct Bar
```

No docblock yet.

Behavior:

- HUD status bar built on a moving overlay, with a label, an enabled word and a target value.

### struct EffectTimer

```c
struct EffectTimer
```

No docblock yet.

Behavior:

- Linked timer entry holding the remaining time or countdown, repeat interval, remaining call count and the callback with its data.

### struct RibbonSegment

```c
struct RibbonSegment
```

No docblock yet.

Behavior:

- Ribbon trail segment of stride 0xB8, holding lifetime, position, scale, two double buffered matrices and the attached particle.

### struct RibbonActor

```c
struct RibbonActor
```

No docblock yet.

Behavior:

- Ribbon actor of 0x54 bytes from the HUD ribbon pool, holding its swoosh track, keys, time, layer, point count and segment tail.

### struct ProjectedMarkTransform

```c
struct ProjectedMarkTransform
```

No docblock yet.

Behavior:

- Fixed point matrix of a projected mark that also exposes the integer position stored in its translation part.

### struct ProjectedMark

```c
struct ProjectedMark
```

No docblock yet.

Behavior:

- Projected mark entry in a linked list, holding its transform and the owner actor of the projected effect.

### struct RibbonWorld

```c
struct RibbonWorld
```

No docblock yet.

Behavior:

- Storage for all HUD ribbon effects, holding the display list, vertex arena, segment and actor pools, timers and projected marks.

### struct Hud

```c
struct Hud
```

No docblock yet.

Behavior:

- HUD allocation shared by session and tutorial, holding two bars, environment and primary colors, glyph lookup tables and the ribbon world.

### struct CItem

```c
struct CItem
```

No docblock yet.

Behavior:

- Menu item slot holding its active flag, state, resource handles, transition progress, value with restore copies and callback addresses.

### struct CItemMenu_t

```c
struct CItemMenu_t
```

No docblock yet.

Behavior:

- Menu of four item slots with an active flag, mode position, last item position, item alpha fade and frame count.

## Functions

None.

---

## Related

- Uses: [vector](Include--Common--vector), [types](Include--types)
- Used By: [aiprofile](Include--Common--aiprofile), [effectcontribution](Include--Common--effectcontribution), [game_session](Include--Common--game_session), [gameplay_transition](Include--Common--gameplay_transition), [navigation_actor_search_views](Include--Common--navigation_actor_search_views), [runtime_declarations](Include--Common--runtime_declarations), [timed_effect_and_item_menu_views](Include--System--timed_effect_and_item_menu_views), [Source/Engine/scene](Source--Engine--scene), [fx](Source--fx), [onscrn](Source--onscrn)
- Related Blobs: none
