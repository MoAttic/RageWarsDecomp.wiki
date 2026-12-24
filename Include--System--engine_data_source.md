<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--System--contact_effect) | [Up](Home) | [Next](Include--System--polytrak2_decodescalarsamples_data)

# engine_data_source

Source: `Include/System/engine_data_source.h`

## Data

### struct EngineSessionHandlers

```c
struct EngineSessionHandlers
```

Handlers of an engine session.

Behavior:

- A session is started, updated and drawn through these three callbacks.

### struct EngineVoiceScaleEntry

```c
struct EngineVoiceScaleEntry
```

Voice scale of one sound.

Behavior:

- The engine reads the scale of a sound by its sound id from this record.

### struct EngineSchedulerState

```c
struct EngineSchedulerState
```

State of the engine scheduler.

Behavior:

- The scheduler keeps its task and audio durations, frame timing, task buffer and intro and credits flags in this record.

### struct EngineRenderState

```c
struct EngineRenderState
```

State of the engine render settings.

Behavior:

- The render code keeps the display list limit, texture cache resource and palette override flag in this record.

### struct EnginePreviewRenderState

```c
struct EnginePreviewRenderState
```

State of the texture preview render.

Behavior:

- The preview keeps the display list limit, the held buttons, the texture cache resource and the palette override flag in this record.

### struct EngineGeometryState

```c
struct EngineGeometryState
```

State of the geometry settings.

Behavior:

- The render code keeps its mode presets, filter overrides, fog, render modes, menu model fill and primitive color overrides in this record.

### struct EngineStdioCarriageReturn

```c
struct EngineStdioCarriageReturn
```

Carriage return text of the standard output.

Behavior:

- The standard output code reads the carriage return string from this record.

### struct EngineMenuModelDefinition

```c
struct EngineMenuModelDefinition
```

PakModelDefinition consumed by Menu_DrawMenuModel.

Behavior:

- A menu model is drawn from its kind, model, variant, offset, scale and rotation speed.

## Functions

None.

---

## Related

- Uses: [box_contact](Include--Common--box_contact), [lightdata](Include--Common--lightdata), [memory_stream_buffer](Include--Common--memory_stream_buffer), [osviscale](Include--Common--osviscale), [runtime_declarations](Include--Common--runtime_declarations), [vector](Include--Common--vector), [types](Include--types)
- Used By: [Include/Engine/Instance/Statinst/statinst](Include--Engine--Instance--Statinst--statinst), [camera](Source--Camera--camera), [channel](Source--Engine--Audio--channel), [gobjinst](Source--Engine--Instance--gobjinst), [instcol](Source--Engine--Unicol--instcol), [geometry](Source--Engine--geometry), [ghot](Source--Engine--ghot), [particle](Source--Engine--particle), [Source/Engine/scene](Source--Engine--scene), [Source/Engine/session](Source--Engine--session), [N64_Eng](Source--Ui--Quag--N64_Eng), [x_stdio](Source--Ui--XFiles--x_stdio), [fx](Source--fx), [onscrn](Source--onscrn)
- Related Blobs: none
