<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Source--Frontend--menu_image) | [Up](Home) | [Next](Source--Frontend--model)

# menuimage

Source: `Include/Frontend/menuimage.h`, `Source/Frontend/menuimage.c`

## Data

### struct MenuImageState

```c
struct MenuImageState
```

The seven words initialized together by Frontend_InitMenuImage.

Behavior:

- Tracks a menu image's resource, colour, transition step, frame and state, which the transition functions advance each frame.

## Functions

### Frontend_InitMenuImage

```c
void Frontend_InitMenuImage(s32 *record, s32 first, s32 second, s32 third, s32 fourth);
```

Resets a menu image to idle with its sprite resource and tint.

Behavior:

- Zeroes `step`, `frame` and `state`, then stores the sprite resource and the three tint components.

Parameters:

- `record`: menu image state to initialise; MUST NOT be null.
- `first`: sprite resource id to draw.
- `second`: red tint, 0 to 255; only the low byte is drawn.
- `third`: green tint, 0 to 255; only the low byte is drawn.
- `fourth`: blue tint, 0 to 255; only the low byte is drawn.

### Frontend_StartMenuImageTransition

```c
void Frontend_StartMenuImageTransition(s32 *record);
```

Starts the menu image animation.

Behavior:

- Sets `step` to 1, `frame` to 0 and `state` to 1 (running), and plays flat sound 3715.

Parameters:

- `record`: menu image state; MUST NOT be null.

### Frontend_AdvanceMenuImageTransition

```c
void Frontend_AdvanceMenuImageTransition(s32 *record);
```

Advances the menu image animation by one step and finishes it at frame 13.

Behavior:

- Adds `step` to `frame`. When `frame` reaches 13 or more, zeroes `frame` and `step` and sets `state` to 2 (complete).

Parameters:

- `record`: menu image state; MUST NOT be null.

Note: An idle or finished image has `step` 0, so the call leaves it unchanged.

### Frontend_GetMenuImageFrame

```c
s32 Frontend_GetMenuImageFrame(s32 *record);
```

Reads the current animation frame of a menu image.

Behavior:

- Returns `frame` without changing the image.

Parameters:

- `record`: menu image state; MUST NOT be null.

Returns: the frame, 0 to 12 while running and 0 when idle or complete.

### Frontend_IsMenuImageTransitionComplete

```c
s32 Frontend_IsMenuImageTransitionComplete(s32 *record);
```

Tells whether the menu image animation has finished.

Behavior:

- Compares `state` with 2 without changing the image.

Parameters:

- `record`: menu image state; MUST NOT be null.

Returns: 1 when complete, otherwise 0.

### Frontend_SetMenuImageResource

```c
void Frontend_SetMenuImageResource(s32 *record, s32 value);
```

Chooses the sprite a menu image draws.

Behavior:

- Stores the value in `resource`.

Parameters:

- `record`: menu image state; MUST NOT be null.
- `value`: sprite resource id.

### Frontend_SetMenuImageColor

```c
void Frontend_SetMenuImageColor(s32 *record, s32 first, s32 second, s32 third);
```

Sets the tint a menu image is drawn with.

Behavior:

- Stores the three components in `color`.

Parameters:

- `record`: menu image state; MUST NOT be null.
- `first`: red, 0 to 255; only the low byte is drawn.
- `second`: green, 0 to 255; only the low byte is drawn.
- `third`: blue, 0 to 255; only the low byte is drawn.

### Frontend_GetMenuImageState

```c
s32 Frontend_GetMenuImageState(s32 *record);
```

Reads whether a menu image is idle, running or complete.

Behavior:

- Returns `state` without changing the image.

Parameters:

- `record`: menu image state; MUST NOT be null.

Returns: 0 idle, 1 animating, 2 complete.

---

## Related

- Uses: [results_player_panels](Include--Frontend--results_player_panels), [rangenode](Include--Render--rangenode)
- Used By: [Source/Achieve/results](Source--Achieve--results), [Source/Frontend/game](Source--Frontend--game), [match_options](Source--Frontend--match_options), [menu_image](Source--Frontend--menu_image), [resident](Source--Frontend--resident), [Source/Frontend/results](Source--Frontend--results), [timed](Source--Frontend--timed), [optiontransition](Source--Menu--optiontransition), [match_reason](Source--Ui--Tsmos--Screens--match_reason), [scenariosetupscreen](Source--Ui--Tsmos--Screens--scenariosetupscreen), [Source/menu](Source--menu), [options](Source--options)
- Related Blobs: none
