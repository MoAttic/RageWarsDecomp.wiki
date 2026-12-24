<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--texture) | [Up](Home) | [Next](Include--Common--timing_world)

# texture_request

Source: `Include/Common/texture_request.h`

## Data

None.

## Functions

### rw_request_texture

```c
static __inline__ void *rw_request_texture(s32 *resource, s32 variation, s32 wait);
```

Requests the texture resource of a bank and variation from the cache, optionally waiting for it. The us-rev1 build skips the palette offset when the variation bypass is on.

Parameters:

- `resource`: Bank resource pair of id and size.
- `variation`: Texture variation index.
- `wait`: Nonzero to wait for the load.

Returns: The requested resource pointer.

### rw_request_texture_sync

```c
static __inline__ void **rw_request_texture_sync(s32 *resource, s32 variation);
```

Requests a texture resource of a bank and variation and waits for the load.

Parameters:

- `resource`: Bank resource pair of id and size.
- `variation`: Texture variation index.

Returns: The loaded resource pointer.

---

## Related

- Uses: [runtime_declarations](Include--Common--runtime_declarations), [types](Include--types)
- Used By: [instcol](Source--Engine--Unicol--instcol), [tengine](Source--Engine--tengine), [textload](Source--Engine--textload), [volume](Source--Engine--volume), [track](Source--Menu--track)
- Related Blobs: none
