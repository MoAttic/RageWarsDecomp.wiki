<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--frag_tag_scores) | [Up](Home) | [Next](Include--Common--game_player_and_menu_state)

# frontend_video_mode

Source: `Include/Common/frontend_video_mode.h`

## Data

### struct FrontendVideoModeParameters

```c
struct FrontendVideoModeParameters
```

Parameters of one frontend video mode.

Behavior:

- Setting a mode MUST apply the size, offsets and borders together.

### struct FrontendVideoDimensions

```c
struct FrontendVideoDimensions
```

Size of a frontend video mode.

Behavior:

- Readers MUST step through the mode table by the whole record.

### struct FrontendScreenViewport

```c
struct FrontendScreenViewport
```

Gameplay camera resized as a screen view.

Behavior:

- A video mode change MUST reset the view origin and size of every linked camera.

### struct VideoViewList

```c
struct VideoViewList
```

Camera group header followed by the default view.

Behavior:

- The default view MUST be resized even when the linked list is empty.

## Functions

None.

---

## Related

- Uses: [gameplay_camera](Include--Common--gameplay_camera), [pak_menu](Include--Common--pak_menu), [sharedplayer](Include--Common--sharedplayer), [textlayermetrics](Include--Common--textlayermetrics), [types](Include--types)
- Used By: [navigation_actor_search_views](Include--Common--navigation_actor_search_views), [runtime_declarations](Include--Common--runtime_declarations), [frontend_address_symbols](Include--Frontend--frontend_address_symbols), [common](Source--Data--common)
- Related Blobs: none
