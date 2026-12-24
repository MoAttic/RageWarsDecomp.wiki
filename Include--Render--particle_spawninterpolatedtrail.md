<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Render--movingai) | [Up](Home) | [Next](Include--Render--player_controller_reset_views)

# particle_spawninterpolatedtrail

Source: `Include/Render/particle_spawninterpolatedtrail.h`

## Data

### struct ResourcePayloadSize

```c
struct ResourcePayloadSize
```

Resource payload and its size.

Behavior:

- Particle code reads the payload pointer and its byte count through this layout.

### struct RncHeader

```c
struct RncHeader
```

Header of a Rob Northen compressed resource.

Behavior:

- The loader reads the method, the decoded size and the packed size of a compressed resource through this layout, and the packed stream starts at the payload byte.

## Functions

None.

---

## Related

- Uses: [packedmeshmaterial](Include--Common--packedmeshmaterial), [sharedplayer](Include--Common--sharedplayer)
- Used By: [portal](Source--Ai--Nav--portal), [ppdecom](Source--Engine--ppdecom)
- Related Blobs: none
