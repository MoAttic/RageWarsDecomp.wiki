<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Ovlgame--player_layouts) | [Up](Home) | [Next](Include--Ovlgame--scene_dispatchandrecyclequeuedtriggers)

# render_buffer_resources

Source: `Include/Ovlgame/render_buffer_resources.h`

## Data

### struct RenderBufferResources

```c
struct RenderBufferResources
```

The render buffer record (g_renderResourceRecord): the resource handles behind the render globals.

Behavior:

- The render code finds the display lists, FIFO, frame buffers, depth buffer and audio heap by their resource handles in this record.

## Functions

None.

---

## Related

- Uses: [types](Include--types)
- Used By: [Source/Engine/session](Source--Engine--session), [note](Source--Menu--Pak--note)
- Related Blobs: none
