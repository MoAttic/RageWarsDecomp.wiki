<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--game_session) | [Up](Home) | [Next](Include--Common--gameplay_movement)

# gameplay_camera

Source: `Include/Common/gameplay_camera.h`

## Data

### struct UnitVtx

```c
struct UnitVtx
```

No docblock yet.

Behavior:

- Packed vertex with 16 bit position, flag, texture coordinates and an RGBA color, laid out for the display list vertex command.

### struct SkyLayerRuntime

```c
struct SkyLayerRuntime
```

No docblock yet.

Behavior:

- Runtime state of one sky layer, holding its list links, descriptor, texture scroll offsets, two vertex rows, throttle, phase, depth, scale and opacity.

Invariants:

- The record is 0x228 bytes; pad8 is a word no code reads.

### struct Scene

```c
struct Scene
```

No docblock yet.

Behavior:

- Embedded camera effect pool of four sky layer entries with free and active intrusive lists and an effect mask.

### struct RaceHeader

```c
struct RaceHeader
```

No docblock yet.

Behavior:

- Header of a per player camera group, holding the camera allocation, camera array, active and view lists, last mode and layout timer.

### struct CameraRuntimeMode

```c
struct CameraRuntimeMode
```

No docblock yet.

Behavior:

- Holds the current camera mode word that the camera update and callback dispatch read.

### struct Lights

```c
struct Lights
```

No docblock yet.

Behavior:

- Pair of directional lights, each with a color, a copy of that color and a direction vector in signed bytes.

Invariants:

- Each light starts on an 8 byte boundary, as in the RSP light record; the record is 0x20 bytes.

### struct GameplayCamera

```c
struct GameplayCamera
```

No docblock yet.

Behavior:

- Complete camera record for one split screen view, holding projection and view matrices, clip planes, bob, shake, environment blend, fade, messages, floor sampling, lights and effect pool state.

Invariants:

- The record is 0xED8 bytes. pad11C, pad2D0 and pad508 hold bytes no code reads.

### struct CameraRenderState

```c
struct CameraRenderState
```

No docblock yet.

Behavior:

- Render view that embeds a gameplay camera after the render mode words and ends with the camera runtime mode.

### struct Shared_CameraModeCallback

```c
struct Shared_CameraModeCallback
```

No docblock yet.

Behavior:

- Table entry holding the function pointer that the camera calls for a given camera mode.

### struct MessageBuffer

```c
struct MessageBuffer
```

No docblock yet.

Behavior:

- Allocation handle with first index and count describing the message storage that follows an owner's primary camera.

### struct ScreenMessageOwner

```c
struct ScreenMessageOwner
```

No docblock yet.

Behavior:

- Per player screen message owner combining a camera group header, the primary camera, message storage and eight shake effects with free and active lists.

## Functions

None.

---

## Related

- Uses: [camera_shake](Include--Common--camera_shake), [session_state](Include--Common--session_state), [sharedplayer](Include--Common--sharedplayer), [vector4f](Include--Common--vector4f), [types](Include--types)
- Used By: [camera_layouts](Include--Camera--camera_layouts), [fade_and_color_blend_views](Include--Camera--fade_and_color_blend_views), [frag_tag_scores](Include--Common--frag_tag_scores), [frontend_video_mode](Include--Common--frontend_video_mode), [menu_match_globals](Include--Common--menu_match_globals), [runtime_declarations](Include--Common--runtime_declarations), [sky_layers](Include--Common--sky_layers), [timing_world](Include--Common--timing_world), [weapon_marker_and_profile_views](Include--Common--weapon_marker_and_profile_views), [scene_resource_preview_and_collision_views](Include--Menu--scene_resource_preview_and_collision_views), [sky_postscreenmessage](Include--Sched--sky_postscreenmessage), [cteamselect](Source--Ai--cteamselect), [player_updateplayercamera](Source--Ai--player_updateplayercamera), [channel](Source--Engine--Audio--channel), [defs](Source--Engine--defs), [particle](Source--Engine--particle), [Source/Engine/session](Source--Engine--session), [prompt](Source--Menu--Pak--prompt)
- Related Blobs: none
