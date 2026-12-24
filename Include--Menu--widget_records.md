<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Menu--track_types) | [Up](Home) | [Next](Include--Menu--Build--definition_data)

# widget_records

Source: `Include/Menu/widget_records.h`

## Data

### struct Args

```c
struct Args
```

A block of ten argument words.

Behavior:

- Carries the ten words that a widget creation call passes along.

### struct Header44

```c
struct Header44
```

The 0x2C byte header block that opens a widget.

Behavior:

- Holds the leading words of a widget that numeric widget creation copies from the widget it replaces.

### struct InstanceHdr

```c
struct InstanceHdr
```

The five word instance header of a widget, readable as plain words or as two header words and a position.

Behavior:

- Holds the placement of a widget instance, which creation copies between widgets.

### struct QuadN64EngDrawNumericWidgetChildren

```c
struct QuadN64EngDrawNumericWidgetChildren
```

Four words that the numeric widget draw reads from its children.

Behavior:

- Gives the numeric widget draw the x, y, z and w values of a child.

## Functions

None.

---

## Related

- Uses: [vector](Include--Common--vector), [types](Include--types)
- Used By: [actorrec](Include--Common--actorrec)
- Related Blobs: none
