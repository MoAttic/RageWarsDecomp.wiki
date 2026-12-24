<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--weapon_unlock_presets) | [Up](Home) | [Next](Include--Common--world)

# widget_tree

Source: `Include/Common/widget_tree.h`

## Data

### struct WidgetRect

```c
struct WidgetRect
```

No docblock yet.

Behavior:

- Screen rectangle in pixels with left, right, top and bottom edges, used for clip, widget and text batch bounds.

### struct WidgetTreeNode

```c
struct WidgetTreeNode
```

A widget seen as a node of the screen tree: links, id, type, bounds and transform.

Behavior:

- Tree edits MUST relink nodes through the parent, next and child pointers.

### struct NodeFrontendReplaceWidgetLinks

```c
struct NodeFrontendReplaceWidgetLinks
```

No docblock yet.

Behavior:

- Widget link triple holding the parent, next sibling and first child pointers.

### struct WidgetNode

```c
struct WidgetNode
```

A widget seen as a link of its parent chain, with its resource id, flags and position.

Behavior:

- Flag queries MUST walk from a widget to the root through the parent pointers.

### struct WidgetFrontendDrawImageWidget

```c
struct WidgetFrontendDrawImageWidget
```

An image widget: the common widget header followed by its image number.

Behavior:

- Drawing MUST show the image at the widget bounds.

### struct WidgetLayout

```c
struct WidgetLayout
```

A widget header followed by four corner colours, as bounds layout and gradient drawing read it.

Behavior:

- Layout MUST derive the draw and hit rectangles from the position, size, offset and scale.

### struct Tree

```c
struct Tree
```

A widget seen by the tree edit functions: links, id, type, flags and position.

Behavior:

- Tree edits MUST keep the parent, next and child links consistent.

### struct t_dldc

```c
struct t_dldc
```

A draw context: origin, flags, scale, alpha and clip region.

Behavior:

- Drawing MUST pass it down the tree by value.

### struct WidgetFrontendUpdateSliderGeometry

```c
struct WidgetFrontendUpdateSliderGeometry
```

A slider part widget, read and resized through its position and size.

Behavior:

- Slider updates MUST move and size the part with these fields.

### struct Slider

```c
struct Slider
```

A slider widget: the widget header and data words followed by its range, value, track bounds and parts.

Behavior:

- The value MUST stay between the minimum and maximum.

### struct BatchRec

```c
struct BatchRec
```

No docblock yet.

Behavior:

- Text batch record with its bounding area, a cursor into the text sprite list and a sprite count.

## Functions

None.

---

## Related

- Uses: [menu_screen_elements](Include--Common--menu_screen_elements), [resident_event_handler](Include--Common--resident_event_handler), [sharedplayer](Include--Common--sharedplayer), [Include/Frontend/frontend](Include--Frontend--frontend), [types](Include--types)
- Used By: [runtime_declarations](Include--Common--runtime_declarations), [frontend_address_symbols](Include--Frontend--frontend_address_symbols), [text_render](Include--Frontend--text_render), [Source/Frontend/game](Source--Frontend--game), [match_options](Source--Frontend--match_options), [menu_choice](Source--Frontend--menu_choice), [Source/Frontend/player](Source--Frontend--player)
- Related Blobs: none
