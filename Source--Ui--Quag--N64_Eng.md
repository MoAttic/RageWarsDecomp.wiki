<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Source--Ui--Quag--E_SMem) | [Up](Home) | [Next](Source--Ui--Smos--SM_SMngr)

# N64_Eng

Source: `Include/Ui/Quag/N64_Eng.h`, `Source/Ui/Quag/N64_Eng.c`

## Data

### struct CommandListController

```c
struct CommandListController
```

No docblock yet.

## Functions

### N64Eng_SetClipBounds

```c
void N64Eng_SetClipBounds(unsigned int left, unsigned int top, unsigned int right, unsigned int bottom);
```

Sets the clip rectangle of numeric widgets: left, top, right and bottom edges.

### N64Eng_GetClipBounds

```c
void N64Eng_GetClipBounds(s32 *leftOut, s32 *topOut, s32 *rightOut, s32 *bottomOut);
```

No docblock yet.

### N64Eng_GetTimeSeconds

```c
f64 N64Eng_GetTimeSeconds(void);
```

No docblock yet.

### N64Eng_RenderNoop

```c
void N64Eng_RenderNoop(void);
```

Perform no operation.

### N64Eng_ResetRenderState

```c
void N64Eng_ResetRenderState(void);
```

No docblock yet.

### N64Eng_GetScreenSize

```c
void N64Eng_GetScreenSize(int *widthOut, int *heightOut);
```

Copy the global two-word record into the two output pointers.

### N64Eng_GetFrameCounter

```c
int N64Eng_GetFrameCounter(void);
```

No docblock yet.

### N64Eng_AdvanceFrameCounter

```c
void N64Eng_AdvanceFrameCounter(void);
```

Increment the global counter g_uiFrameCounter.

### N64Eng_RegisterNumericWidgetClass

```c
void N64Eng_RegisterNumericWidgetClass(void);
```

No docblock yet.

### N64Eng_DispatchNumericWidgetEvent

```c
s32 N64Eng_DispatchNumericWidgetEvent(struct Tree *eventTarget, s32 eventId, s32 eventCode, s32 eventValue, s32 repeatCount);
```

No docblock yet.

### N64Eng_DrawNumericWidgetChildren

```c
void N64Eng_DrawNumericWidgetChildren(void *widget, Args args);
```

No docblock yet.

### N64Eng_DecrementNumericWidget

```c
void N64Eng_DecrementNumericWidget(void *widgetStorage);
```

No docblock yet.

### N64Eng_IncrementNumericWidget

```c
void N64Eng_IncrementNumericWidget(void *widgetStorage);
```

No docblock yet.

### N64Eng_SetLinkedCommand100

```c
int N64Eng_SetLinkedCommand100(struct CommandListController *object);
```

Reset the object state and mark non-type-eight linked records.

### N64Eng_SetLinkedCommand200

```c
int N64Eng_SetLinkedCommand200(struct CommandListController *object);
```

No docblock yet.

### N64Eng_SetLinkedCommand100WithSound

```c
s32 N64Eng_SetLinkedCommand100WithSound(struct CommandListController *commandListController);
```

No docblock yet.

### N64Eng_HandleNumericIncrement

```c
s32 N64Eng_HandleNumericIncrement(void *widgetStorage, s32 eventId, s32 eventPayload, s32 eventValue, s32 fifth);
```

No docblock yet.

### N64Eng_HandleNumericDecrement

```c
s32 N64Eng_HandleNumericDecrement(void *widgetStorage, s32 eventId, s32 eventPayload, s32 eventValue, s32 fifth);
```

No docblock yet.

### N64Eng_CancelSelectionRepeat

```c
int N64Eng_CancelSelectionRepeat(void *object, int eventKind, unsigned int event, int subcode);
```

Apply state two for event class three when the subcode is six or seven.

### TickSelectionRepeat

```c
s32 TickSelectionRepeat(void *widget);
```

No docblock yet.

### N64Eng_FreeNumericWidget

```c
s32 N64Eng_FreeNumericWidget(void *allocation);
```

No docblock yet.

---

## Related

- Uses: [record](Include--Common--record), [statepair](Include--Common--statepair), [numeric_widget_event_table](Include--Data--Ui--numeric_widget_event_table), [ribbon_blend_resource_data](Include--Data--Ui--ribbon_blend_resource_data), [engine_data_source](Include--System--engine_data_source), [types](Include--types)
- Used By: [rectangle_draw](Include--Common--rectangle_draw), [node](Source--Frontend--node), [Source/Menu/Event/widget](Source--Menu--Event--widget), [SM_SMngr](Source--Ui--Smos--SM_SMngr), [SM_Xlate](Source--Ui--Smos--SM_Xlate), [Source/Ui/Smos/menu](Source--Ui--Smos--menu), [smp_button](Source--Ui--Tsmos--Smp--smp_button), [smp_overlay](Source--Ui--Tsmos--Smp--smp_overlay), [smp_slider](Source--Ui--Tsmos--Smp--smp_slider), [initfrontendmenus](Source--Ui--Tsmos--initfrontendmenus), [tsmos_initializeeuropeanfrontend](Source--Ui--Tsmos--tsmos_initializeeuropeanfrontend), [tsmos_updatefrontend](Source--Ui--Tsmos--tsmos_updatefrontend), [Source/menu](Source--menu)
- Related Blobs: none
