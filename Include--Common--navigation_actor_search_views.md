<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--name) | [Up](Home) | [Next](Include--Common--navigation_graph)

# navigation_actor_search_views

Source: `Include/Common/navigation_actor_search_views.h`

## Data

### struct WeaponSelectionDefinition

```c
struct WeaponSelectionDefinition
```

A character definition as weapon selection reads it.

Behavior:

- Selection MUST take one of the three slot groups.

### struct PlayerWeaponsGetAmmoCapacity

```c
struct PlayerWeaponsGetAmmoCapacity
```

A player as the ammo capacity lookup sees it.

Behavior:

- The lookup MUST use the character definition unless a match uses profile bonuses.

### struct PlayerViewRenderListNode

```c
struct PlayerViewRenderListNode
```

A listed player as first person weapon drawing sees it.

Behavior:

- Drawing MUST match the player camera against the view.

### struct PlayerViewListNode

```c
struct PlayerViewListNode
```

A listed player as third person drawing sees it.

Behavior:

- Drawing MUST skip the player whose camera is the view.

### struct Node_Weapons_EndRound

```c
struct Node_Weapons_EndRound
```

A listed player as the round end sees it.

Behavior:

- The round end MUST flag every listed player.

### struct PlayerTimeScaleListNode

```c
struct PlayerTimeScaleListNode
```

A listed player as the time scale broadcast sees it.

Behavior:

- The broadcast MUST reach every listed player.

### struct PlayerPositionListNode

```c
struct PlayerPositionListNode
```

A listed player as the nearest player search sees it.

Behavior:

- The search MUST compare squared distances.

### struct StickInput

```c
struct StickInput
```

A controller profile as the stick readers see it.

Behavior:

- Readers MUST take the stick position from the previous sample bytes.

### struct StickPlayer

```c
struct StickPlayer
```

A player as the four way stick lookup sees it.

Behavior:

- The lookup MUST read the stick through the player controller.

## Functions

None.

---

## Related

- Uses: [actor_definition](Include--Common--actor_definition), [aiprofile](Include--Common--aiprofile), [albank_s](Include--Common--albank_s), [alparam_s](Include--Common--alparam_s), [archive_chunk_images](Include--Common--archive_chunk_images), [argb_color](Include--Common--argb_color), [audio_effect_chain](Include--Common--audio_effect_chain), [audio_loaddecodedsamples](Include--Common--audio_loaddecodedsamples), [cartridgereadworker](Include--Common--cartridgereadworker), [characterselectionroot](Include--Common--characterselectionroot), [cheatcode](Include--Common--cheatcode), [colorentry](Include--Common--colorentry), [ctx](Include--Common--ctx), [frontend_video_mode](Include--Common--frontend_video_mode), [geometry_blend_and_instance_views](Include--Common--geometry_blend_and_instance_views), [group](Include--Common--group), [hud_effects](Include--Common--hud_effects), [label](Include--Common--label), [level_actor](Include--Common--level_actor), [lightdata](Include--Common--lightdata), [loadout](Include--Common--loadout), [manager](Include--Common--manager), [match_settings](Include--Common--match_settings), [menu_model_preview](Include--Common--menu_model_preview), [menu_screen_elements](Include--Common--menu_screen_elements), [mtx](Include--Common--mtx), [multiplayeroptions](Include--Common--multiplayeroptions), [navigation_node_and_route_views](Include--Common--navigation_node_and_route_views), [note_state](Include--Common--note_state), [objb](Include--Common--objb), [object_instance_transform_and_render_views](Include--Common--object_instance_transform_and_render_views), [osviscale](Include--Common--osviscale), [player_item_inventory](Include--Common--player_item_inventory), [player_join_requests](Include--Common--player_join_requests), [Include/Common/results](Include--Common--results), [resultsoptionsscreen](Include--Common--resultsoptionsscreen), [round_session](Include--Common--round_session), [runtime_declarations](Include--Common--runtime_declarations), [sharedplayer](Include--Common--sharedplayer), [soundvoicepool](Include--Common--soundvoicepool), [texture](Include--Common--texture), [vector4f](Include--Common--vector4f), [virtual_pager](Include--Common--virtual_pager), [weapon_unlock_presets](Include--Common--weapon_unlock_presets), [worldsortentry](Include--Common--worldsortentry), [types](Include--types), [control](Source--Engine--control)
- Used By: [cteamselect](Source--Ai--cteamselect)
- Related Blobs: none
