<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--shared_scratch) | [Up](Home) | [Next](Include--Common--sky_layers)

# sharedplayer

Source: `Include/Common/sharedplayer.h`

## Data

### struct Box

```c
struct Box
```

No docblock yet.

Behavior:

- Axis-aligned bounding box stored as minimum and maximum corner vectors.

### struct MemoryUsageStats

```c
struct MemoryUsageStats
```

No docblock yet.

Behavior:

- Single integer counter reporting a memory usage value.

### struct Shared_Quad

```c
struct Shared_Quad
```

No docblock yet.

Behavior:

- Four-word value read either as integer transport words or as quaternion float coefficients.

### struct Profile

```c
struct Profile
```

No docblock yet.

Behavior:

- Saved player profile record holding name, progress, unlock and achievement flags, best times and per-slot level bits.

### struct Matrix

```c
struct Matrix
```

No docblock yet.

Behavior:

- Sixteen-float transform matrix stored as a flat array.

### struct Shared_Slot

```c
struct Shared_Slot
```

No docblock yet.

Behavior:

- Powerup slot with an owned flag and an action id where -1 marks the slot free.

### struct PlayerActionPhysics

```c
struct PlayerActionPhysics
```

No docblock yet.

Behavior:

- Action-resource physics header carrying the player movement gravity, independent of allocated ribbon segments.

### struct Character

```c
struct Character
```

No docblock yet.

Behavior:

- Character definition record behind a player's definition pointer: the common actor header, then the player intelligence settings named as in the retail CPlayerIntelligence_t record.

### struct Saved

```c
struct Saved
```

No docblock yet.

Behavior:

- Saved status record with four word values, a flag, eight bytes and a checksum over the preceding 20 bytes.

## Functions

None.

---

## Related

- Uses: [cache_allocresourceblock](Include--Cache--cache_allocresourceblock), [actor_definition](Include--Common--actor_definition), [small_records](Include--Common--small_records), [vector](Include--Common--vector), [types](Include--types)
- Used By: [collision_ray](Include--Anim--collision_ray), [voice_and_spatial_source_views](Include--Audio--voice_and_spatial_source_views), [collision_sweep_views](Include--Camera--collision_sweep_views), [fade_and_color_blend_views](Include--Camera--fade_and_color_blend_views), [actorrec](Include--Common--actorrec), [actorresourceheader](Include--Common--actorresourceheader), [ai_behaviour_types](Include--Common--ai_behaviour_types), [aiprofile](Include--Common--aiprofile), [animation](Include--Common--animation), [animation_pool](Include--Common--animation_pool), [animationtriggerdefinition](Include--Common--animationtriggerdefinition), [approachlocation](Include--Common--approachlocation), [audio_loaddecodedsamples](Include--Common--audio_loaddecodedsamples), [box_contact](Include--Common--box_contact), [breakable_hits](Include--Common--breakable_hits), [colorentry](Include--Common--colorentry), [effectcontribution](Include--Common--effectcontribution), [frag_tag_scores](Include--Common--frag_tag_scores), [frontend_video_mode](Include--Common--frontend_video_mode), [gameplay_camera](Include--Common--gameplay_camera), [gameplay_movement](Include--Common--gameplay_movement), [gameplay_transition](Include--Common--gameplay_transition), [group](Include--Common--group), [integerstate2c](Include--Common--integerstate2c), [label](Include--Common--label), [level_actor](Include--Common--level_actor), [level_input](Include--Common--level_input), [level_placement](Include--Common--level_placement), [listheader](Include--Common--listheader), [listnode](Include--Common--listnode), [lldivresult](Include--Common--lldivresult), [loadout](Include--Common--loadout), [localdecoderange](Include--Common--localdecoderange), [material_tree](Include--Common--material_tree), [menu_model_preview](Include--Common--menu_model_preview), [menu_screen_setup](Include--Common--menu_screen_setup), [model_tree_region_operations](Include--Common--model_tree_region_operations), [motion_step](Include--Common--motion_step), [mtx](Include--Common--mtx), [multiplayeroptions](Include--Common--multiplayeroptions), [name](Include--Common--name), [navigation_actor_search_views](Include--Common--navigation_actor_search_views), [navigation_graph](Include--Common--navigation_graph), [numberpadscreen](Include--Common--numberpadscreen), [obj](Include--Common--obj), [objb](Include--Common--objb), [object_instance_transform_and_render_views](Include--Common--object_instance_transform_and_render_views), [output](Include--Common--output), [packedmeshmaterial](Include--Common--packedmeshmaterial), [pak_menu](Include--Common--pak_menu), [pak_player_panel](Include--Common--pak_player_panel), [pak_profile_load](Include--Common--pak_profile_load), [pickup_entry_tables](Include--Common--pickup_entry_tables), [player_action_and_pose_views](Include--Common--player_action_and_pose_views), [player_pool_and_inode_cache_views](Include--Common--player_pool_and_inode_cache_views), [player_score_table](Include--Common--player_score_table), [probe](Include--Common--probe), [propgeometry](Include--Common--propgeometry), [rec](Include--Common--rec), [rendersettings](Include--Common--rendersettings), [rendersortrecord](Include--Common--rendersortrecord), [Include/Common/results](Include--Common--results), [resultsoptionsscreen](Include--Common--resultsoptionsscreen), [runtime_declarations](Include--Common--runtime_declarations), [scene_switch](Include--Common--scene_switch), [selectionscreenstate](Include--Common--selectionscreenstate), [self](Include--Common--self), [shared_optionsscreen](Include--Common--shared_optionsscreen), [shared_particleinstance](Include--Common--shared_particleinstance), [shared_scratch](Include--Common--shared_scratch), [sky_layers](Include--Common--sky_layers), [snapshot_actor](Include--Common--snapshot_actor), [soundvoicepool](Include--Common--soundvoicepool), [track_spline](Include--Common--track_spline), [vector4f](Include--Common--vector4f), [virtual_pager](Include--Common--virtual_pager), [weapon_marker_and_profile_views](Include--Common--weapon_marker_and_profile_views), [widget_tree](Include--Common--widget_tree), [world](Include--Common--world), [worldsortentry](Include--Common--worldsortentry), [gobjinst_layouts](Include--Engine--Instance--gobjinst_layouts), [polycol_tracegeometry](Include--Engine--Unicol--Polycol--polycol_tracegeometry), [events_layouts](Include--Engine--events_layouts), [attack_selectweightedattackbehavior](Include--Game--attack_selectweightedattackbehavior), [doublebits](Include--Math--doublebits), [optioneditstate](Include--Menu--optioneditstate), [pak_profile_prompt_views](Include--Menu--pak_profile_prompt_views), [playersettings](Include--Menu--playersettings), [scene_resource_preview_and_collision_views](Include--Menu--scene_resource_preview_and_collision_views), [teammenu](Include--Menu--teammenu), [track_types](Include--Menu--track_types), [animation_frame_and_ribbon_views](Include--Render--animation_frame_and_ribbon_views), [material_color_and_fog_views](Include--Render--material_color_and_fog_views), [Include/Render/movingai](Include--Render--movingai), [particle_spawninterpolatedtrail](Include--Render--particle_spawninterpolatedtrail), [player_controller_reset_views](Include--Render--player_controller_reset_views), [rangenode](Include--Render--rangenode), [simple_instance_record](Include--Scene--simple_instance_record), [polytrak2_decodescalarsamples_data](Include--System--polytrak2_decodescalarsamples_data), [aim_types](Include--Weapons--aim_types), [weapon_switch_actions](Include--Weapons--weapon_switch_actions), [cbarrel](Source--Ai--cbarrel), [playerai](Source--Ai--playerai), [weaponai](Source--Ai--weaponai), [audioworld](Source--Engine--Audio--audioworld), [channel](Source--Engine--Audio--channel), [sequencer](Source--Engine--Audio--sequencer), [heap](Source--Engine--Cache--heap), [gobjinst](Source--Engine--Instance--gobjinst), [instcol](Source--Engine--Unicol--instcol), [control](Source--Engine--control), [events](Source--Engine--events), [ghot](Source--Engine--ghot), [lighting](Source--Engine--lighting), [particle](Source--Engine--particle), [rumble](Source--Engine--rumble), [Source/Engine/scene](Source--Engine--scene), [event](Source--Menu--Level--event), [identifier](Source--Menu--identifier), [dynlight](Source--Ovlgame--dynlight), [pakinterfacescreen](Source--Ui--Tsmos--Screens--pakinterfacescreen), [x_plus](Source--Ui--XFiles--x_plus), [multi](Source--multi), [ovlgame](Source--ovlgame)
- Related Blobs: none
