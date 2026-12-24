<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--packed) | [Up](Home) | [Next](Include--Common--pak_enter_player_options)

# packedmeshmaterial

Source: `Include/Common/packedmeshmaterial.h`

## Data

### struct CROMSection

```c
struct CROMSection
```

Section zero of a packed mesh material, named after the original CROMSection record.

Behavior:

- Rumble_ExpandMeshMaterial MUST expand it into a MeshMaterial.

### struct MeshMaterial

```c
struct MeshMaterial
```

Runtime material of a mesh, named after the original CGameSection record.

Behavior:

- Drawing reads its flags, render mode, texture and colors to set the graphics state.

## Functions

None.

---

## Related

- Uses: [sharedplayer](Include--Common--sharedplayer), [types](Include--types)
- Used By: [particle_spawninterpolatedtrail](Include--Render--particle_spawninterpolatedtrail), [geometry](Source--Engine--geometry), [mattable](Source--Engine--mattable)
- Related Blobs: none
