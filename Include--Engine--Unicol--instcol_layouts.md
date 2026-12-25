<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Engine--Instance--insthdr_layouts) | [Up](Home) | [Next](Include--Engine--Unicol--Polycol--polycol_tracegeometry)

# instcol_layouts

Source: `Include/Engine/Unicol/instcol_layouts.h`

## Data

### struct HitSelf

```c
struct HitSelf
```

The contact ray of a projectile, as InstCol_ProcessEntityContacts receives it from the collision dispatch.

Behavior:

- Holds one BoxContactRay whose projectile is a particle. The ray supplies the response settings, the bounds of the move and the fraction of the nearest hit so far.

Invariants:

- Starts at the first byte of the BoxContactRay, so both pointers address the same record.

## Functions

None.

---

## Related

- Uses: [box_contact](Include--Common--box_contact), [types](Include--types)
- Used By: [instcol](Source--Engine--Unicol--instcol)
- Related Blobs: none
