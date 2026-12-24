<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--ai_behaviour_types) | [Up](Home) | [Next](Include--Common--alauxbus_s)

# aiprofile

Source: `Include/Common/aiprofile.h`

## Data

### struct PlayerHudEffect

```c
struct PlayerHudEffect
```

No docblock yet.

Behavior:

- Reset record of the HUD effect block inside the player record. Holds slot, owner, state, scale, frame, angle, phase, mode, position, flags and count.

### struct AiProfile

```c
struct AiProfile
```

No docblock yet.

Behavior:

- Saved profile of one player. Holds round totals and counts, control settings, character, name, round flags, team and difficulty.

### struct ResourceLoadState

```c
struct ResourceLoadState
```

No docblock yet.

Behavior:

- Load state of a resource. Holds the handle and two bookkeeping words that are cleared together on release.

### struct Player

```c
struct Player
```

No docblock yet.

Behavior:

- Runtime record of one player. Holds actor parts, position, orientation, movement and weapon flags, controller state, profile links and HUD data.

### struct CCameraText_t

```c
struct CCameraText_t
```

No docblock yet.

Behavior:

- Camera text message node in a doubly linked pool. Holds timing, alpha, kind, text pointer, position and scale.

### struct ModelBlend

```c
struct ModelBlend
```

No docblock yet.

Behavior:

- Model blend record of an actor. Holds the kind, model index, blend target, effect offset, collision flags and options, material flags and height.

### struct AnimationEventHeader

```c
struct AnimationEventHeader
```

No docblock yet.

Behavior:

- Header of the event section of an animation resource. Holds the event count at offset 0x4, and the event entries start eight bytes in.

### struct CollisionQuery

```c
struct CollisionQuery
```

No docblock yet.

Behavior:

- Collision query record made of seven 32 bit words.

## Functions

None.

---

## Related

- Uses: [hud_effects](Include--Common--hud_effects), [level_actor](Include--Common--level_actor), [model_instance](Include--Common--model_instance), [sharedplayer](Include--Common--sharedplayer), [small_records](Include--Common--small_records), [vector4f](Include--Common--vector4f), [option_and_text_layer_views](Include--Menu--option_and_text_layer_views), [types](Include--types), [onscrn](Source--onscrn)
- Used By: [actorrec](Include--Common--actorrec), [ai_behaviour_types](Include--Common--ai_behaviour_types), [effectcontribution](Include--Common--effectcontribution), [gameplay_transition](Include--Common--gameplay_transition), [integerstate2c](Include--Common--integerstate2c), [label](Include--Common--label), [menu_screen_elements](Include--Common--menu_screen_elements), [multiplayeroptions](Include--Common--multiplayeroptions), [navigation_actor_search_views](Include--Common--navigation_actor_search_views), [navigation_node_and_route_views](Include--Common--navigation_node_and_route_views), [obj](Include--Common--obj), [pak_enter_player_options](Include--Common--pak_enter_player_options), [pickup_entry_tables](Include--Common--pickup_entry_tables), [player_action_and_pose_views](Include--Common--player_action_and_pose_views), [player_item_inventory](Include--Common--player_item_inventory), [Include/Common/results](Include--Common--results), [runtime_declarations](Include--Common--runtime_declarations), [self](Include--Common--self), [sky_layers](Include--Common--sky_layers), [textlayermetrics](Include--Common--textlayermetrics), [virtual_pager](Include--Common--virtual_pager), [weapon_marker_and_profile_views](Include--Common--weapon_marker_and_profile_views), [polycol_tracegeometry](Include--Engine--Unicol--Polycol--polycol_tracegeometry), [player_updatefragtagselection_data](Include--Gfx--player_updatefragtagselection_data), [cmenuprofile_opentimedplayerdialog](Include--Menu--Misc--cmenuprofile_opentimedplayerdialog), [setup_setupnamespinner](Include--Multi--setup_setupnamespinner), [ovlgame_initializeplayerpool](Include--Ovlgame--ovlgame_initializeplayerpool), [Include/Ovlgame/player_layouts](Include--Ovlgame--player_layouts), [rangenode](Include--Render--rangenode), [match_qualifies](Source--Achieve--match_qualifies), [playerai](Source--Ai--playerai), [channel](Source--Engine--Audio--channel), [graphics_math](Source--Engine--graphics_math), [sched](Source--Engine--sched), [optiontransition](Source--Menu--optiontransition), [initial](Source--Multi--initial)
- Related Blobs: none
