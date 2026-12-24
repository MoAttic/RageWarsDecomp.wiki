<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Menu--player_settings_text) | [Up](Home) | [Next](Include--Menu--scene_resource_preview_and_collision_views)

# playersettings

Source: `Include/Menu/playersettings.h`

## Data

### struct MenuCMenuProfileUpdatePlayerAnimationChoice

```c
struct MenuCMenuProfileUpdatePlayerAnimationChoice
```

A live profile menu as the animation choice row reads it.

Behavior:

- Gives the animation choice update the player it changes and the input that picked the choice.

### struct PlayerProfileMenuContext

```c
struct PlayerProfileMenuContext
```

A live profile menu with its owning player and controller.

Behavior:

- Gives profile menu handlers the player and the controller they act on.

### struct GameSpeedMenuValue

```c
struct GameSpeedMenuValue
```

A live game speed menu.

Behavior:

- Tells the game speed menu which controller is changing the value.

### struct PlayerDialogMenuContext

```c
struct PlayerDialogMenuContext
```

A live dialog menu whose player word is the selecting player.

Behavior:

- Gives dialog handlers the player whose selection they act on.

### struct ProfileModeMenuContext

```c
struct ProfileModeMenuContext
```

A live profile mode menu.

Behavior:

- Gives the profile mode handlers the player whose mode is being chosen.

## Functions

None.

---

## Related

- Uses: [sharedplayer](Include--Common--sharedplayer), [built_menu](Include--Menu--built_menu), [types](Include--types)
- Used By: [runtime_declarations](Include--Common--runtime_declarations), [cmenuprofile_opentimedplayerdialog](Include--Menu--Misc--cmenuprofile_opentimedplayerdialog)
- Related Blobs: none
