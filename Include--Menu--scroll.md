<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Menu--scene_resource_preview_and_collision_views) | [Up](Home) | [Next](Include--Menu--smp_records)

# scroll

Source: `Include/Menu/scroll.h`

## Data

### struct MenuListWidget

```c
struct MenuListWidget
```

A list widget with its kind, item extent, owner, ten key entries, current index and count.

Behavior:

- Shows a scrolling list of keys, which the owner moves through by index.

### struct Scroll

```c
struct Scroll
```

A scroll record with its bar pointer at offset 0x44, its length, count and current item.

Behavior:

- Tracks the position of a scroll bar over a list, so the list can show the right window of items.

### struct MenuSliderWidget

```c
struct MenuSliderWidget
```

A slider widget with its kind, item extent, bar, length, count, current item and mode.

Behavior:

- Shows a slider whose bar the menu moves over its length, which the options screens use for volume and similar values.

## Functions

None.

---

## Related

- Uses: [runtime_declarations](Include--Common--runtime_declarations), [smp_records](Include--Menu--smp_records), [types](Include--types)
- Used By: [teammenu](Include--Menu--teammenu), [match_options](Source--Frontend--match_options), [extraoptions](Source--Menu--extraoptions), [Source/Menu/player](Source--Menu--player), [smp_button](Source--Ui--Tsmos--Smp--smp_button), [Source/menu](Source--menu), [options](Source--options)
- Related Blobs: none
