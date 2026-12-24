<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Data--Ui--numeric_widget_event_table) | [Up](Home) | [Next](Include--Data--Ui--type_text_event_table)

# ribbon_blend_resource_data

Source: `Include/Data/Ui/ribbon_blend_resource_data.h`

## Data

### struct RibbonBlendKeyData

```c
struct RibbonBlendKeyData
```

Morph indexes Key with stride 20. Graphu64_ScaleVector reads XYZ; the two remaining words are retained by the resource, not pointers.

Behavior:

- A ribbon blend reads the key position from three floats of this record.

## Functions

None.

---

## Related

- Uses: [types](Include--types)
- Used By: [tsmos_setmodeoneflag](Source--Data--tsmos_setmodeoneflag), [N64_Eng](Source--Ui--Quag--N64_Eng)
- Related Blobs: none
