<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Data--Ui--event_handler_record) | [Up](Home) | [Next](Include--Data--Ui--ribbon_blend_resource_data)

# numeric_widget_event_table

Source: `Include/Data/Ui/numeric_widget_event_table.h`

## Data

### struct NumericWidgetEventTable

```c
struct NumericWidgetEventTable
```

Eight handlers and the sentinel, then a retained object-boundary word. N64Eng_DispatchNumericWidgetEvent reads event/target/handler at +0/+4/+8.

Behavior:

- A numeric widget finds its event handler in eight rows, ended by a sentinel.

## Functions

None.

---

## Related

- Uses: [event_handler_record](Include--Data--Ui--event_handler_record)
- Used By: [N64_Eng](Source--Ui--Quag--N64_Eng)
- Related Blobs: none
