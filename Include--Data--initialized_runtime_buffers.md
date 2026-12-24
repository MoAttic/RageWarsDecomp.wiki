<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Data--g_unlockgatedlistscreen) | [Up](Home) | [Next](Include--Data--rest_source_records)

# initialized_runtime_buffers

Source: `Include/Data/initialized_runtime_buffers.h`

## Data

### struct GraphicsTaskYieldBufferImage

```c
struct GraphicsTaskYieldBufferImage
```

These ROM images occupy memory reused for runtime buffers. The word view retains the linker's original address relocations; the other view describes the byte names or 64-bit-aligned OS/RSP storage used after initialization.

Behavior:

- The yield buffer is read as initialized words at startup and as 64 bit RSP storage afterwards.

### struct AudioWorkerStackImage

```c
struct AudioWorkerStackImage
```

ROM image of the audio worker stack.

Behavior:

- The audio worker stack is read as initialized words at startup and as 64 bit stack storage afterwards.

## Functions

None.

---

## Related

- Uses: [types](Include--types)
- Used By: [Source/Data/Frontend/J/constants](Source--Data--Frontend--J--constants)
- Related Blobs: none
