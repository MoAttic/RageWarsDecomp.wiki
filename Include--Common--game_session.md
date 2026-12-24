<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--game_player_and_menu_state) | [Up](Home) | [Next](Include--Common--gameplay_camera)

# game_session

Source: `Include/Common/game_session.h`

## Data

### struct GameSession

```c
struct GameSession
```

No docblock yet.

Behavior:

- Aggregate state of one running game session, holding the display ring, world, HUD, player pools, screen message owners, render settings and fade transition.

## Functions

None.

---

## Related

- Uses: [display](Include--Common--display), [hud_effects](Include--Common--hud_effects), [player_pool_and_inode_cache_views](Include--Common--player_pool_and_inode_cache_views), [rendersettings](Include--Common--rendersettings), [session_state](Include--Common--session_state), [world](Include--Common--world), [types](Include--types), [channel](Source--Engine--Audio--channel)
- Used By: [handle_unlocked_level_selection_body](Include--Menu--handle_unlocked_level_selection_body), [actionai](Source--Ai--Devices--actionai), [actionhit](Source--Ai--Devices--actionhit), [damageai](Source--Ai--Devices--damageai), [Source/Ai/Nav/player](Source--Ai--Nav--player), [player_updateplayercamera](Source--Ai--player_updateplayercamera), [T2SoundElement](Source--Engine--Audio--T2SoundElement), [sequence](Source--Engine--Cinema--sequence), [Source/Frontend/game](Source--Frontend--game), [resident](Source--Frontend--resident), [timed](Source--Frontend--timed), [Source/Menu/Items/game](Source--Menu--Items--game), [snapshot](Source--Menu--Pak--snapshot), [timer](Source--Menu--Pak--timer), [Source/Menu/pak](Source--Menu--pak), [initial](Source--Multi--initial), [Source/Ovlgame/player](Source--Ovlgame--player), [smp_overlay](Source--Ui--Tsmos--Smp--smp_overlay), [tsmos_setidletimer](Source--Ui--Tsmos--tsmos_setidletimer), [fx](Source--fx), [Source/menu](Source--menu), [onscrn](Source--onscrn), [options](Source--options), [pause](Source--pause)
- Related Blobs: none
