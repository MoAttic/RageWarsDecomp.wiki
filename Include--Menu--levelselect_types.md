<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Menu--image_and_display_command_views) | [Up](Home) | [Next](Include--Menu--menu_advancefademeter)

# levelselect_types

Source: `Include/Menu/levelselect_types.h`

## Data

### struct LevelSelectDescriptor

```c
struct LevelSelectDescriptor
```

Partial view of a level select descriptor whose flag word sits at offset 0x2D8.

Behavior:

- Tells the level select screen how a level entry is flagged.

### struct LevelSelectOwner

```c
struct LevelSelectOwner
```

Partial view of the level select owner whose descriptor pointer sits at offset 0xC.

Behavior:

- Lets the level select code reach the descriptor of the level on show.

## Functions

None.

---

## Related

- Uses: [types](Include--types)
- Used By: [encoded](Source--Menu--encoded)
- Related Blobs: none
