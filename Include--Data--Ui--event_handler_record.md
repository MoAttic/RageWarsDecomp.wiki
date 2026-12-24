<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Data--Decode--decode) | [Up](Home) | [Next](Include--Data--Ui--numeric_widget_event_table)

# event_handler_record

Source: `Include/Data/Ui/event_handler_record.h`

## Data

### struct EventHandlerRecord

```c
struct EventHandlerRecord
```

One entry of a screen's event handler table: the event id, the id of the screen it is addressed to, and the handler (a text address inside the screen's overlay, 0 when the event is only acknowledged).

Behavior:

- A screen finds the handler of an event by walking its table of these rows.

## Functions

None.

---

## Related

- Uses: [types](Include--types)
- Used By: [numeric_widget_event_table](Include--Data--Ui--numeric_widget_event_table), [type_text_event_table](Include--Data--Ui--type_text_event_table), [rest_source_records](Include--Data--rest_source_records)
- Related Blobs: none
