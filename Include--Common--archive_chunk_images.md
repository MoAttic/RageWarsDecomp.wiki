<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--approachlocation) | [Up](Home) | [Next](Include--Common--argb_color)

# archive_chunk_images

Source: `Include/Common/archive_chunk_images.h`

## Data

### struct ArchiveOwnedImageSlot

```c
struct ArchiveOwnedImageSlot
```

No docblock yet.

Behavior:

- Image slot that records its owner. Holds the owner id, a flag half word and 32 bytes of slot data.

### struct ResourceFrontendUpdateImageReleaseTimers

```c
struct ResourceFrontendUpdateImageReleaseTimers
```

No docblock yet.

Behavior:

- Resource record visited by the frontend image release timer update. Holds a data pointer and a flag word.

### struct TimerFrontendUpdateImageReleaseTimers

```c
struct TimerFrontendUpdateImageReleaseTimers
```

No docblock yet.

Behavior:

- Timer record of the frontend image release update. Holds the owner id and the remaining delay.

### struct ArchiveImageReleasePool

```c
struct ArchiveImageReleasePool
```

No docblock yet.

Behavior:

- Pool of pending image releases. Holds a resource array with its count and a timer array with its count.

### struct ArchiveOwnedImageEntry

```c
struct ArchiveOwnedImageEntry
```

No docblock yet.

Behavior:

- Entry of loaded images with owned slots. Holds an active flag, 96 image buffers, the slot page array, the font record pointer and a reference count.

### struct PoolFrontendReleaseActiveChunkImages

```c
struct PoolFrontendReleaseActiveChunkImages
```

No docblock yet.

Behavior:

- Pool of active image entries released by the frontend. Holds the entry count and the entry array pointer.

### struct Style

```c
struct Style
```

No docblock yet.

Behavior:

- Widget style. Holds horizontal and vertical scale factors and five style values.

### struct UiWidget

```c
struct UiWidget
```

No docblock yet.

Behavior:

- Node of the user interface widget tree. Holds the name, sibling and child links, type, flags and four value words.

### struct ArchiveTextureEntry

```c
struct ArchiveTextureEntry
```

No docblock yet.

Behavior:

- Texture entry of an archive. Holds the image handle, flags, bit depth, width, height, palette count and pixel and palette offsets.

### struct FileHeader

```c
struct FileHeader
```

No docblock yet.

Behavior:

- Header of an archive file. Exposes the texture entry array pointer at offset 0x25C.

### struct Pair2C

```c
struct Pair2C
```

No docblock yet.

Behavior:

- View of a record exposing two consecutive bytes at offset 0x2C.

### struct ButtonWidget

```c
struct ButtonWidget
```

No docblock yet.

Behavior:

- Button widget. Holds pointers to the normal, highlighted and pressed image pairs at offset 0x2C.

## Functions

None.

---

## Related

- Uses: [runtime_declarations](Include--Common--runtime_declarations), [Include/Frontend/frontend](Include--Frontend--frontend), [types](Include--types)
- Used By: [navigation_actor_search_views](Include--Common--navigation_actor_search_views), [runtime_declarations](Include--Common--runtime_declarations), [archivedata](Include--Frontend--archivedata), [frontend_address_symbols](Include--Frontend--frontend_address_symbols)
- Related Blobs: none
