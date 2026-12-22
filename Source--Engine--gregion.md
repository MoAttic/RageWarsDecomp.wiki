<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Source--Engine--graphics_math) | [Up](Home) | [Next](Source--Engine--lighting)

# gregion

Source: `Include/Engine/gregion.h`, `Source/Engine/gregion.c`

## Data

### struct Node75

```c
struct Node75
```

No docblock yet.

## Functions

### edge

```c
static inline void edge(CVector3 *out, CVector3 *a, CVector3 *b);
```

No docblock yet.

### normalize_copy

```c
static inline void normalize_copy(CVector3 *out, CVector3 *in);
```

No docblock yet.

### Region_GetPolygonUpQuat

```c
CQuatern *Region_GetPolygonUpQuat(CQuatern *out, Triangle *polygon);
```

No docblock yet.

### Region_GetCachedUpQuat

```c
CQuatern *Region_GetCachedUpQuat(CQuatern *out, Triangle *polygon);
```

No docblock yet.

### Region_TestPolygonSlopeFlag

```c
s32 Region_TestPolygonSlopeFlag(Triangle *polygon);
```

No docblock yet.

### Region_ComputePointBounds

```c
void Region_ComputePointBounds(f32 *pointBounds, s32 pointCount, CVector3 *pointCursor);
```

No docblock yet.

### cross_edges

```c
static inline CVector3 *cross_edges(CVector3 *out, Node75 *node);
```

No docblock yet.

### Region_ScaleWordsToFloats

```c
void Region_ScaleWordsToFloats(void *wordStorage);
```

No docblock yet.

### Region_DecodePackedRegion

```c
void Region_DecodePackedRegion(CGameRegion *dst, Packed *src, char *base, int vertexCount, char *extra);
```

No docblock yet.

### Region_IsPointInTriangleXZ

```c
s32 Region_IsPointInTriangleXZ(Node75 *triangle, f32 x, f32 z);
```

No docblock yet.

### Region_GetNodeEdgeCross

```c
CVector3 *Region_GetNodeEdgeCross(CVector3 *out, Node75 *node);
```

No docblock yet.

### Region_GetNodeNormal

```c
CVector3 *Region_GetNodeNormal(CVector3 *out, Node75 *node);
```

No docblock yet.

### cross_node_edges

```c
static inline void cross_node_edges(Node75 *node);
```

No docblock yet.

### Region_GetPolygonHeight

```c
f32 Region_GetPolygonHeight(Node75 *node, f32 x, f32 z);
```

No docblock yet.

### Region_GetCachedCeilingNormal

```c
CVector3 *Region_GetCachedCeilingNormal(CVector3 *out, Node75 *node);
```

No docblock yet.

### Region_GetModelBlendByte58

```c
s32 Region_GetModelBlendByte58(s32 modelId);
```

No docblock yet.

### Region_GetModelBlendByte59

```c
s32 Region_GetModelBlendByte59(s32 modelId);
```

No docblock yet.

### Region_GetTriangleEdgeAngle

```c
f32 Region_GetTriangleEdgeAngle(Triangle *triangle, s32 edgeIndex);
```

No docblock yet.

### Region_SetNodeGroupFlag

```c
void Region_SetNodeGroupFlag(struct ModelTreeNode *modelTreeNode);
```

No docblock yet.

### Region_ClearNodeGroupFlag

```c
void Region_ClearNodeGroupFlag(struct ModelTreeNode *modelTreeNode);
```

No docblock yet.

### Region_SetNodeGroupHeight

```c
f32 Region_SetNodeGroupHeight(u16 *modelTreeNode, f32 height);
```

No docblock yet.

### Region_MarkMatchingNodes

```c
void Region_MarkMatchingNodes(struct ModelTreeNode *modelTreeNode, u16 matchingModelId);
```

No docblock yet.

### Region_UnmarkMatchingNodes

```c
void Region_UnmarkMatchingNodes(struct ModelTreeNode *modelTreeNode, u16 matchingModelId);
```

No docblock yet.

### Region_SetMatchingVertexHeights

```c
f32 Region_SetMatchingVertexHeights(u16 *modelTreeNode, f32 height, u16 modelId);
```

No docblock yet.

### Region_ExpandPointBounds

```c
void Region_ExpandPointBounds(f32 *bounds, s32 pointCount, CVector3 *points);
```

No docblock yet.

### Region_ComputeHorizontalBounds

```c
void Region_ComputeHorizontalBounds(void *boundsStorage, s32 pointCount, void *pointStorage);
```

No docblock yet.

### Gregion_ExpandHorizontalBounds

```c
void Gregion_ExpandHorizontalBounds(f32 *bounds, s32 pointCount, CVector3 *points);
```

Expand the four-float X/Z bounds in bounds over pointCount packed vectors.

### Gregion_NoOperation

```c
void Gregion_NoOperation(void);
```

Empty entry point that sits directly after Gregion_ExpandHorizontalBounds.

### Gregion_ShiftColorHue

```c
void Gregion_ShiftColorHue(s8 hue, u8 redArg, u8 greenArg, u8 blueArg, u8 *redOut, u8 *green_out, u8 *blue_out);
```

No docblock yet.

### Gregion_DesaturateColor

```c
void Gregion_DesaturateColor(u8 amount, u8 r, u8 g, u8 b, u8 *outR, u8 *outG, u8 *outB);
```

No docblock yet.

### Gregion_DarkenColor

```c
void Gregion_DarkenColor(unsigned char percent, unsigned char r, unsigned char g, unsigned char b, unsigned char *outR, unsigned char *outG, unsigned char *outB);
```

No docblock yet.

---

## Related

- Uses: [model_tree_region_operations](Include--Common--model_tree_region_operations), [obj](Include--Common--obj), [packed](Include--Common--packed), [vector](Include--Common--vector)
- Used By: [scene_updateanddrawworld](Include--Scene--scene_updateanddrawworld), [Source/Ai/Devices/movingai](Source--Ai--Devices--movingai), [spawnai](Source--Ai--Devices--spawnai), [actor](Source--Ai--Nav--actor), [Source/Ai/player](Source--Ai--player), [player_updateplayercamera](Source--Ai--player_updateplayercamera), [camera](Source--Camera--camera), [gsky](Source--Camera--gsky), [sky](Source--Camera--sky), [graphu64_getcachedsurfacenormal](Source--Data--Engine--graphu64_getcachedsurfacenormal), [gobjinst](Source--Engine--Instance--gobjinst), [insthdr](Source--Engine--Instance--insthdr), [unicol](Source--Engine--Unicol--unicol), [graphics_math](Source--Engine--graphics_math), [lighting](Source--Engine--lighting), [particle](Source--Engine--particle)
- Related Blobs: none
