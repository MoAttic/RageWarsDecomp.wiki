<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Ai--nav_behavior_callback_rows) | [Up](Home) | [Next](Include--Ai--player_updatefragtagselection)

# player_layouts

Source: `Include/Ai/player_layouts.h`

## Data

### struct RegionColor

```c
struct RegionColor
```

A color of a level region.

Behavior:

- Each channel runs from 0 to 255.

### struct RegionSet

```c
struct RegionSet
```

The attributes of a level region, as the level data stores them.

Behavior:

- A jump pad travel moves the player toward jumpPadEnd along an arc of jumpPadHeight over jumpPadTime.

## Functions

None.

---

## Related

- Uses: [vector](Include--Common--vector), [types](Include--types)
- Used By: [Source/Ai/player](Source--Ai--player), [player_updateplayercamera](Source--Ai--player_updateplayercamera), [gsky](Source--Camera--gsky), [gobjinst](Source--Engine--Instance--gobjinst), [insthdr](Source--Engine--Instance--insthdr), [collide](Source--Engine--Unicol--collide), [polycol](Source--Engine--Unicol--polycol), [gregion](Source--Engine--gregion), [ai](Source--ai)
- Related Blobs: none
