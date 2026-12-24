<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Frontend--frontend_drawmodelpreview) | [Up](Home) | [Next](Include--Frontend--join_player_names)

# game_options_labels

Source: `Include/Frontend/game_options_labels.h`

## Data

None.

## Functions

### gameOptionsLabel

```c
static inline char *gameOptionsLabel(s32 index);
```

Returns the label text of an options row: the clear, colour and resolution choice labels by index.

Parameters:

- `index`: Options row index, 0 to 5.

Returns: The label text, or null for an index without a label.

---

## Related

- Uses: [runtime_declarations](Include--Common--runtime_declarations), [types](Include--types)
- Used By: [Source/Frontend/game](Source--Frontend--game), [Source/menu](Source--menu), [options](Source--options)
- Related Blobs: none
