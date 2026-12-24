<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Menu--pak_load) | [Up](Home) | [Next](Include--Menu--pak_profile_prompt_views)

# pak_preview_views

Source: `Include/Menu/pak_preview_views.h`

## Data

### struct PakPreview

```c
struct PakPreview
```

The start of a saved snapshot as the pak menu previews it: time, player and world values.

Behavior:

- The pak menu MUST read preview text from the loaded snapshot without changing it.

## Functions

None.

---

## Related

- Uses: [types](Include--types)
- Used By: [snapshot_payload](Include--Menu--Pak--snapshot_payload), [volume](Source--Engine--volume)
- Related Blobs: none
