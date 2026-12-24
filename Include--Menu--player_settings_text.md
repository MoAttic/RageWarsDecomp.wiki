<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Menu--pak_records) | [Up](Home) | [Next](Include--Menu--playersettings)

# player_settings_text

Source: `Include/Menu/player_settings_text.h`

## Data

### struct PlayerOptions

```c
struct PlayerOptions
```

A player's option record: the record an owner holds at 0x5D8, or the defaults g_playerPartnerNameFallback.

Behavior:

- Holds the name text and option bytes of a player, which the settings screens show when they list the player.

### struct PlayerSettingsTextHolder

```c
struct PlayerSettingsTextHolder
```

Partial view of a settings text holder whose owner pointer sits at offset 0x1C.

Behavior:

- Lets the settings text code reach the owner whose option record it prints.

### struct SceneMaskLabelItem

```c
struct SceneMaskLabelItem
```

Partial view of a scene mask label item with its flag word at offset 8 and its text table at 0x14.

Behavior:

- Gives the scene mask label the flags that choose its text and the table it picks from.

## Functions

None.

---

## Related

- Uses: [textlayermetrics](Include--Common--textlayermetrics), [types](Include--types)
- Used By: [game_and_player_options](Include--Menu--Items--game_and_player_options), [initial](Source--Multi--initial), [confirming](Source--Ovlgame--confirming)
- Related Blobs: none
