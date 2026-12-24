<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Menu--pak_records) | [Up](Home) | [Next](Include--Menu--playersettings)

# player_settings_text

Source: `Include/Menu/player_settings_text.h`

## Data

### struct PlayerOptions

```c
struct PlayerOptions
```

A player's option record as the settings screens edit it: the record an owner holds at 0x5D8, or the defaults g_playerPartnerNameFallback.

Behavior:

- Settings rows MUST edit this record through the player of the menu, or the fallback record when there is none.

### struct MenuPlayerContext

```c
struct MenuPlayerContext
```

The head of a live menu block, up to the player the menu belongs to.

Behavior:

- Menu callbacks MUST reach the menu entries and the owning player through this layout.

## Functions

None.

---

## Related

- Uses: [textlayermetrics](Include--Common--textlayermetrics), [built_menu](Include--Menu--built_menu), [types](Include--types)
- Used By: [game_and_player_options](Include--Menu--Items--game_and_player_options), [playerai](Source--Ai--playerai), [playerstate](Source--Menu--Misc--playerstate), [initial](Source--Multi--initial), [confirming](Source--Ovlgame--confirming)
- Related Blobs: none
