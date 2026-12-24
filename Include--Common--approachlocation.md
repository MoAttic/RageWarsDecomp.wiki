<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--animationtriggerdefinition) | [Up](Home) | [Next](Include--Common--archive_chunk_images)

# approachlocation

Source: `Include/Common/approachlocation.h`

## Data

None.

## Functions

### approach

```c
static inline void approach(struct LevelActor *actor,struct LevelActor *target,struct LevelActor *referenceActor,CVector3 *posp,s32 *roomp);
```

Finds a position beside a target actor: offsets from the target along the direction away from the reference actor by both actor radii plus the approach margin, then copies the model position at that point.

Parameters:

- `actor`: Actor that approaches.
- `target`: Actor being approached.
- `referenceActor`: Actor that defines the approach direction, or null for a zero direction.
- `posp`: Receives the resulting position.
- `roomp`: Receives the room of the resulting position.

---

## Related

- Uses: [playerai_playerai](Include--Ai--Playerai--playerai_playerai), [level_actor](Include--Common--level_actor), [probe](Include--Common--probe), [rendersortrecord](Include--Common--rendersortrecord), [runtime_declarations](Include--Common--runtime_declarations), [sharedplayer](Include--Common--sharedplayer), [small_records](Include--Common--small_records), [sky_postscaledscreenmessage_data](Include--Fx--sky_postscaledscreenmessage_data), [types](Include--types)
- Used By: [Include/Engine/Instance/Statinst/statinst](Include--Engine--Instance--Statinst--statinst), [polycol_tracegeometry](Include--Engine--Unicol--Polycol--polycol_tracegeometry), [weapon_switch_actions](Include--Weapons--weapon_switch_actions), [playerai](Source--Ai--playerai), [breakable_motion_zeros](Source--Data--Engine--breakable_motion_zeros), [graphu64_getcachedsurfacenormal](Source--Data--Engine--graphu64_getcachedsurfacenormal), [instcol](Source--Engine--Unicol--instcol), [lighting](Source--Engine--lighting), [visdata_decoderegiongrid](Source--Engine--visdata_decoderegiongrid)
- Related Blobs: none
