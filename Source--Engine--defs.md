<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Source--Engine--curve) | [Up](Home) | [Next](Source--Engine--early_math_literals)

# defs

Source: `Include/Engine/defs.h`, `Source/Engine/defs.c`

## Data

### struct LightNode

```c
struct LightNode
```

No docblock yet.

## Functions

### Defs_GetMemorySize

```c
u32 Defs_GetMemorySize(void);
```

No docblock yet.

### Defs_MoveMemory

```c
void Defs_MoveMemory(u8 *split, u8 *source, s32 byteCount);
```

No docblock yet.

### Defs_CompareMemory

```c
s32 Defs_CompareMemory(u8 *leftBytes, u8 *rightBytes, s32 byteCount);
```

No docblock yet.

### Defs_FindSortedValue

```c
s32 Defs_FindSortedValue(void *entries, s32 entryCount, s32 value);
```

No docblock yet.

### Defs_FindSortedGroupRange

```c
s32 Defs_FindSortedGroupRange(u32 *keys, s32 entryCount, u32 group, s32 *firstOut, s32 *last);
```

No docblock yet.

### Defs_GetBitArrayByteCount

```c
int Defs_GetBitArrayByteCount(int bitCount);
```

No docblock yet.

### Defs_TestBit

```c
s32 Defs_TestBit(void *bitArray, s32 index);
```

No docblock yet.

### Defs_SetBitValue

```c
void Defs_SetBitValue(u8 *bitArray, s32 index, s32 found);
```

No docblock yet.

### Defs_ToggleBit

```c
void Defs_ToggleBit(u8 *bytes, s32 index);
```

No docblock yet.

### Defs_CosineEase

```c
f32 Defs_CosineEase(f32 fraction);
```

No docblock yet.

### Defs_IsAddressInStaticRanges

```c
int Defs_IsAddressInStaticRanges(u32 callback);
```

Return whether an address lies within one of three recognized ranges.

### Defs_IsAddressInBufferRanges

```c
int Defs_IsAddressInBufferRanges(u32 address);
```

No docblock yet.

### Defs_IsAddressInCodeRanges

```c
int Defs_IsAddressInCodeRanges(u32 callback);
```

No docblock yet.

### Defs_NoOperation

```c
void Defs_NoOperation(void);
```

No docblock yet.

### Defs_FormatIntegerValue

```c
void Defs_FormatIntegerValue(char *buffer, const char *format, s32 value);
```

Formats one value into buffer.

### Defs_FormatSingleInteger

```c
void Defs_FormatSingleInteger(char *buffer, const char *format, s32 value);
```

Formats one value into buffer.

### Defs_FormatThreeIntegers

```c
void Defs_FormatThreeIntegers(char *buffer, const char *format, s32 first, s32 second, s32 third);
```

Formats three values into buffer.

### Defs_FormatFourIntegers

```c
void Defs_FormatFourIntegers(char *buffer, const char *format, s32 first, s32 second, s32 third, s32 fourth);
```

Formats four values into buffer.

### Defs_ReadResourceWord

```c
s32 Defs_ReadResourceWord(s32 byteOffset);
```

No docblock yet.

### Defs_SetupPointLights

```c
void Defs_SetupPointLights(struct GameplayCamera *camera);
```

No docblock yet.

### Defs_ToggleSavedFlag

```c
void Defs_ToggleSavedFlag(void);
```

No docblock yet.

---

## Related

- Uses: [gameplay_camera](Include--Common--gameplay_camera), [lightdata](Include--Common--lightdata), [objb](Include--Common--objb), [types](Include--types)
- Used By: [Source/Achieve/match](Source--Achieve--match), [Source/Achieve/results](Source--Achieve--results), [actor](Source--Ai--Nav--actor), [nav](Source--Ai--nav), [camera](Source--Camera--camera), [RAXPlayer](Source--Engine--Audio--RAXPlayer), [audioworld](Source--Engine--Audio--audioworld), [Source/Engine/Cache/cache](Source--Engine--Cache--cache), [gobjinst](Source--Engine--Instance--gobjinst), [vhandler](Source--Engine--Virtual--vhandler), [particle](Source--Engine--particle), [Source/Engine/scene](Source--Engine--scene), [Source/Engine/session](Source--Engine--session), [volume](Source--Engine--volume), [focus](Source--Frontend--focus), [menu_choice](Source--Frontend--menu_choice), [Source/Menu/Items/game](Source--Menu--Items--game), [Source/Menu/Items/player](Source--Menu--Items--player), [playerstate](Source--Menu--Misc--playerstate), [button](Source--Menu--Pak--button), [note](Source--Menu--Pak--note), [profile](Source--Menu--Pak--profile), [snapshot](Source--Menu--Pak--snapshot), [timer](Source--Menu--Pak--timer), [character_unlocks](Source--Menu--character_unlocks), [Source/Menu/pak](Source--Menu--pak), [unlocklist](Source--Menu--unlocklist), [Source/Ovlgame/scene](Source--Ovlgame--scene), [scenariosetupscreen](Source--Ui--Tsmos--Screens--scenariosetupscreen), [Source/achieve](Source--achieve), [ai](Source--ai), [linkdata](Source--linkdata), [Source/menu](Source--menu), [options](Source--options)
- Related Blobs: none
