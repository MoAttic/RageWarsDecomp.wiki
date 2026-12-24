<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Menu--Pak--save_snapshot) | [Up](Home) | [Next](Include--Multi--initial_layouts)

# snapshot_payload

Source: `Include/Menu/Pak/snapshot_payload.h`

## Data

### struct PakSnapshotHeader

```c
struct PakSnapshotHeader
```

A snapshot payload starts with its total length, the last word of which is the checksum, then the number of note bytes saved.

Behavior:

- A reader MUST verify both before using the payload.

### struct PreviewTextValue

```c
struct PreviewTextValue
```

A saved snapshot up to its respawn health, printed beside a preview.

Behavior:

- The pak menu MUST show the value as a number.

### struct ControllerPakPayload

```c
struct ControllerPakPayload
```

The block the Controller Pak menus work on, read as bytes, header, snapshot or preview.

Behavior:

- Readers MUST choose the view that matches what was loaded.

## Functions

None.

---

## Related

- Uses: [save_snapshot](Include--Menu--Pak--save_snapshot), [pak_preview_views](Include--Menu--pak_preview_views), [types](Include--types)
- Used By: [snapshot](Source--Menu--Pak--snapshot), [timer](Source--Menu--Pak--timer)
- Related Blobs: none
