<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--alparam_s) | [Up](Home) | [Next](Include--Common--animation)

# alsequenceplayer

Source: `Include/Common/alsequenceplayer.h`

## Data

None.

## Functions

### postNextSeqEvent

```c
static inline void postNextSeqEvent(ALSeqPlayer *seqp);
```

Posts the next sequence reference event of a sequence player: reads the next delta, wraps the sequence back to the loop start when the loop end is reached, and queues the event delayed by delta ticks scaled by microseconds per tick.

Parameters:

- `seqp`: Sequence player to advance.

---

## Related

- Uses: [albank_s](Include--Common--albank_s), [runtime_declarations](Include--Common--runtime_declarations), [types](Include--types), [pakinterfacescreen](Source--Ui--Tsmos--Screens--pakinterfacescreen)
- Used By: none
- Related Blobs: none
