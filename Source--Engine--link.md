<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Source--Engine--lighting) | [Up](Home) | [Next](Source--Engine--lists)

# link

Source: `Include/Engine/link.h`, `Source/Engine/link.c`

## Data

### struct VertexColorMeshView

```c
struct VertexColorMeshView
```

No docblock yet.

### struct LinkTriggerRecord

```c
struct LinkTriggerRecord
```

No docblock yet.

## Functions

### Link_GetLightAnimationOffset

```c
f32 Link_GetLightAnimationOffset(SceneLightVolume *link);
```

No docblock yet.

### Link_AnimateVertexColors

```c
void Link_AnimateVertexColors(VertexColorMeshView *object, u8 *colors);
```

No docblock yet.

### Link_CaptureVertexColors

```c
void Link_CaptureVertexColors(VertexColorMeshView *object, u8 *colors);
```

No docblock yet.

### Link_SumWorldSectionCounts

```c
s32 Link_SumWorldSectionCounts(void);
```

No docblock yet.

### Link_ApplyPackedVertexDeltas

```c
void Link_ApplyPackedVertexDeltas(s32 table, s32 count, CVector3 *vtx);
```

No docblock yet.

---

## Related

- Uses: [gameplay_sound_table](Include--Common--gameplay_sound_table), [level_actor](Include--Common--level_actor), [listheader](Include--Common--listheader), [resident_event_handler](Include--Common--resident_event_handler), [runtime_declarations](Include--Common--runtime_declarations), [trigger_and_float_value_operations](Include--Common--trigger_and_float_value_operations), [vector4f](Include--Common--vector4f), [world](Include--Common--world), [types](Include--types)
- Used By: [Include/Engine/Instance/Statinst/statinst](Include--Engine--Instance--Statinst--statinst), [linktables](Source--Data--Overlays--Actor--linktables), [Source/Engine/scene](Source--Engine--scene), [trigger_links](Source--Engine--trigger_links)
- Related Blobs: none
