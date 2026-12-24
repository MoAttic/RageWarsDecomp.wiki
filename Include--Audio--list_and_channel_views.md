<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Audio--externs) | [Up](Home) | [Next](Include--Audio--song_player_views)

# list_and_channel_views

Source: `Include/Audio/list_and_channel_views.h`

## Data

### struct AudioVoiceListLinks

```c
struct AudioVoiceListLinks
```

Previous and next links of a voice list.

Behavior:

- Voice lists chain their nodes through these two pointers.

### struct LinkPair

```c
struct LinkPair
```

A pair of link pointers.

Behavior:

- Code that passes two linked resources at once uses this pair.

### struct Bytes12

```c
struct Bytes12
```

A block of twelve raw bytes.

Behavior:

- Code that copies twelve bytes at a time treats the span as one value.

## Functions

None.

---

## Related

- Uses: [listnode](Include--Common--listnode), [runtime_declarations](Include--Common--runtime_declarations), [types](Include--types)
- Used By: none
- Related Blobs: none
