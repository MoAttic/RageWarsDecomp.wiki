<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--audio_context) | [Up](Home) | [Next](Include--Common--audio_initialize)

# audio_effect_chain

Source: `Include/Common/audio_effect_chain.h`

## Data

### struct ALResampler_s28

```c
struct ALResampler_s28
```

No docblock yet.

Behavior:

- Resampler filter of 0x28 bytes. Holds its filter, state pointer, ratio, unity pitch, delta and a first run flag.

### struct ALFilter_s14_2

```c
struct ALFilter_s14_2
```

No docblock yet.

Behavior:

- Base audio filter node of 0x14 bytes. Holds the source filter, command handler, parameter setter, input and output pointers and the filter type.

### struct ALResampler_s

```c
struct ALResampler_s
```

No docblock yet.

Behavior:

- Resampler filter with a control update queue. Holds its filter, state, ratio, unity pitch, delta, first run flag, control list and tail, and motion value.

### struct ALDelay28

```c
struct ALDelay28
```

No docblock yet.

Behavior:

- One delay line of the effect chain. Holds input and output offsets, feed forward and feedback coefficients, gain, modulation resampler values and the low pass pointer.

### struct ALFx

```c
struct ALFx
```

No docblock yet.

Behavior:

- Effects filter such as reverb. Holds its filter, the delay buffer base and input, the buffer length, the delay array, section count and parameter handle.

### struct ALFilter_u1

```c
struct ALFilter_u1
```

No docblock yet.

Behavior:

- Untyped base audio filter node. Holds the source filter, command handler, parameter setter, input and output pointers and the filter type.

## Functions

None.

---

## Related

- Uses: [resident_event_handler](Include--Common--resident_event_handler), [small_records](Include--Common--small_records), [types](Include--types)
- Used By: [navigation_actor_search_views](Include--Common--navigation_actor_search_views), [runtime_declarations](Include--Common--runtime_declarations)
- Related Blobs: none
