<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--statepair) | [Up](Home) | [Next](Include--Common--struct_fade_meter_record)

# stream

Source: `Include/Common/stream.h`

## Data

### struct Stream

```c
struct Stream
```

Decoder state of a packed curve stream.

Behavior:

- Seeking MUST reload the coefficients when the segment changes.

## Functions

None.

---

## Related

- Uses: [resident_event_handler](Include--Common--resident_event_handler), [runtime_declarations](Include--Common--runtime_declarations), [types](Include--types)
- Used By: [localdecoderange](Include--Common--localdecoderange), [Include/Game/soundinfo](Include--Game--soundinfo), [compressed_motion](Source--Engine--Anim--compressed_motion)
- Related Blobs: none
