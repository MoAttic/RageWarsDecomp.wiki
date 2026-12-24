<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--ccollisionsetup_t) | [Up](Home) | [Next](Include--Common--characterselectionroot)

# channel_set

Source: `Include/Common/channel_set.h`

## Data

### struct Header

```c
struct Header
```

An opaque 204 byte header block.

Behavior:

- Reserves the bytes of a header that frontend and audio code copy or pass around as one unit.

### struct AudioChannelVoiceNode

```c
struct AudioChannelVoiceNode
```

No docblock yet.

Behavior:

- Voice node of a channel set, pairing a list link with the voice header.

### struct ChannelSet

```c
struct ChannelSet
```

No docblock yet.

Behavior:

- Set of 32 channel voice nodes with an owner, split between a free list and an active list, each with its own header.

## Functions

None.

---

## Related

- Uses: [small_records](Include--Common--small_records), [types](Include--types)
- Used By: [audio_context](Include--Common--audio_context), [listnode](Include--Common--listnode), [Include/Frontend/frontend](Include--Frontend--frontend)
- Related Blobs: none
