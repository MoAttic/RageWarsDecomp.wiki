<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--frag_tag_scores) | [Up](Home) | [Next](Include--Common--game_player_and_menu_state)

# frontend_video_mode

Source: `Include/Common/frontend_video_mode.h`

## Data

### struct FrontendVideoModeParameters

```c
struct FrontendVideoModeParameters
```

No docblock yet.

Behavior:

- Holds the parameters of one frontend video mode, namely its width, viewport height, horizontal and vertical offsets and border sizes.

### struct FrontendVideoDimensions

```c
struct FrontendVideoDimensions
```

No docblock yet.

Behavior:

- Holds the width and height of a frontend video mode, followed by five further mode words.

### struct FrontendScreenViewport

```c
struct FrontendScreenViewport
```

No docblock yet.

Behavior:

- Views a frontend screen viewport as a linked list node, exposing its width, height and x and y position.

### struct VideoViewList

```c
struct VideoViewList
```

No docblock yet.

Behavior:

- The list of screen views of a camera group with the group's last mode and layout timer, followed by the default view.

## Functions

None.

---

## Related

- Uses: [pak_menu](Include--Common--pak_menu), [sharedplayer](Include--Common--sharedplayer), [textlayermetrics](Include--Common--textlayermetrics), [types](Include--types)
- Used By: [navigation_actor_search_views](Include--Common--navigation_actor_search_views), [runtime_declarations](Include--Common--runtime_declarations), [frontend_address_symbols](Include--Frontend--frontend_address_symbols), [common](Source--Data--common)
- Related Blobs: none
