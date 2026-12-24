<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--sharedplayer) | [Up](Home) | [Next](Include--Common--small_records)

# sky_layers

Source: `Include/Common/sky_layers.h`

## Data

### struct Host

```c
struct Host
```

No docblock yet.

Behavior:

- Partial view of a sky host actor exposing its stalled flag at offset 0x24 and its speed.

### struct CROMSkyLayer

```c
struct CROMSkyLayer
```

No docblock yet.

Behavior:

- Sky layer definition with texture id, tint and environment colors, spin, scale, phase and throttle rates, alpha and flags.

### struct Effect

```c
struct Effect
```

No docblock yet.

Behavior:

- Sky effect instance with its definition pointer, mask, resource, two angles, timer, velocity, scale and offsets.

## Functions

None.

---

## Related

- Uses: [aiprofile](Include--Common--aiprofile), [gameplay_camera](Include--Common--gameplay_camera), [resident_event_handler](Include--Common--resident_event_handler), [sharedplayer](Include--Common--sharedplayer), [types](Include--types)
- Used By: [sky_postscreenmessage](Include--Sched--sky_postscreenmessage), [cartridge_dma_and_audio_timing_views](Include--Texture--cartridge_dma_and_audio_timing_views), [textload_loadtextureframe](Include--Texture--textload_loadtextureframe), [vhandler](Source--Engine--Virtual--vhandler)
- Related Blobs: none
