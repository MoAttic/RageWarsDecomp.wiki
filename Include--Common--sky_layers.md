<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--sharedplayer) | [Up](Home) | [Next](Include--Common--small_records)

# sky_layers

Source: `Include/Common/sky_layers.h`

## Data

### struct Host

```c
struct Host
```

Camera that hosts a sky rotor.

Behavior:

- A boost MUST apply only while bob is not suppressed; height scaling uses the camera position.

### struct CROMSkyLayer

```c
struct CROMSkyLayer
```

Sky layer definition loaded from the level.

Behavior:

- Flag 1 MUST scale depth by host height and flag 2 MUST place the layer at the floor limit.

### struct Effect

```c
struct Effect
```

Sky layer runtime record being initialized.

Behavior:

- Initialization MUST clear the scroll, throttle and phase before the layer updates.

## Functions

None.

---

## Related

- Uses: [aiprofile](Include--Common--aiprofile), [gameplay_camera](Include--Common--gameplay_camera), [resident_event_handler](Include--Common--resident_event_handler), [sharedplayer](Include--Common--sharedplayer), [types](Include--types)
- Used By: [sky_postscreenmessage](Include--Sched--sky_postscreenmessage), [cartridge_dma_and_audio_timing_views](Include--Texture--cartridge_dma_and_audio_timing_views), [textload_loadtextureframe](Include--Texture--textload_loadtextureframe), [vhandler](Source--Engine--Virtual--vhandler)
- Related Blobs: none
