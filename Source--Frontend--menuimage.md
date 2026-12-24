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

Clears the step, frame and state of a menu image and stores its resource and three colour values.

Behavior:

- Resets a menu image to idle and stores the sprite resource and the three tint values it will use.

Parameters:

- `record`: menu image record.
- `first`: resource value.
- `second`: first colour value.
- `third`: second colour value.
- `fourth`: third colour value.

### Frontend_StartMenuImageTransition

```c
void Frontend_StartMenuImageTransition(s32 *record);
```

Starts a menu image transition: step 1, frame 0, state 1, and plays a sound.

Behavior:

- Begins the menu image animation from its first frame and plays a sound.

Parameters:

- `record`: menu image record.

### Frontend_AdvanceMenuImageTransition

```c
void Frontend_AdvanceMenuImageTransition(s32 *record);
```

Advances the transition frame by the step and, at frame 13, clears frame and step and sets state 2.

Behavior:

- Steps the menu image animation by one frame. At the last frame the animation stops and the image reports itself complete.

Parameters:

- `record`: menu image record.

### Frontend_GetMenuImageFrame

```c
s32 Frontend_GetMenuImageFrame(s32 *record);
```

Reads the transition frame of a menu image.

Behavior:

- Returns the current animation frame of the menu image.

Parameters:

- `record`: menu image record.

Returns: the frame field.

### Frontend_IsMenuImageTransitionComplete

```c
s32 Frontend_IsMenuImageTransitionComplete(s32 *record);
```

Tests whether the menu image has reached the transition complete state.

Behavior:

- Returns nonzero once the menu image animation has finished.

Parameters:

- `record`: menu image record.

Returns: nonzero when the state is 2.

### Frontend_SetMenuImageResource

```c
void Frontend_SetMenuImageResource(s32 *record, s32 value);
```

Stores the resource value of a menu image.

Behavior:

- Chooses which sprite resource the menu image draws.

Parameters:

- `record`: menu image record.
- `value`: resource value.

### Frontend_SetMenuImageColor

```c
void Frontend_SetMenuImageColor(s32 *record, s32 first, s32 second, s32 third);
```

Stores the three colour values of a menu image.

Behavior:

- Sets the three tint values the menu image is drawn with.

Parameters:

- `record`: menu image record.
- `first`: first colour value.
- `second`: second colour value.
- `third`: third colour value.

### Frontend_GetMenuImageState

```c
s32 Frontend_GetMenuImageState(s32 *record);
```

Reads the state of a menu image.

Behavior:

- Returns whether the menu image is idle, animating or complete.

Parameters:

- `record`: menu image record.

Returns: the state field.

---

## Related

- Uses: [results_player_panels](Include--Frontend--results_player_panels), [rangenode](Include--Render--rangenode)
- Used By: [Source/Achieve/results](Source--Achieve--results), [Source/Frontend/game](Source--Frontend--game), [match_options](Source--Frontend--match_options), [menu_image](Source--Frontend--menu_image), [resident](Source--Frontend--resident), [Source/Frontend/results](Source--Frontend--results), [timed](Source--Frontend--timed), [optiontransition](Source--Menu--optiontransition), [match_reason](Source--Ui--Tsmos--Screens--match_reason), [scenariosetupscreen](Source--Ui--Tsmos--Screens--scenariosetupscreen), [Source/menu](Source--menu), [options](Source--options)
- Related Blobs: none
