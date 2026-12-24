<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--shared_voidcallback) | [Up](Home) | [Next](Include--Common--sky_layers)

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

### struct Settings

```c
struct Settings
```

No docblock yet.

Behavior:

- Partial view of the settings block exposing the two option flags at offsets 0x78 and 0x80.

### struct Held

```c
struct Held
```

No docblock yet.

Behavior:

- Partial view of a held actor exposing its type byte, flag word at 0x100 and option word at 0x122C.

### struct Model

```c
struct Model
```

No docblock yet.

Behavior:

- Partial view of a model definition exposing its class, flag word, eight slot entries and weapon height.

### struct Shared_Quad

```c
struct Shared_Quad
```

No docblock yet.

Behavior:

- Four-word value read either as integer transport words or as quaternion float coefficients.

### struct Mount

```c
struct Mount
```

No docblock yet.

Behavior:

- Holds a mount's embedded animation record and its current animation selector.

### struct Rider

```c
struct Rider
```

No docblock yet.

Behavior:

- Rider state with facing direction, frame record, throttle, target player, heading, base position, speed, change value and aim direction.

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

### struct Controls

```c
struct Controls
```

No docblock yet.

Behavior:

- Partial view of a player control record exposing the control mode, team and active flag.

### struct Shared_Emitter

```c
struct Shared_Emitter
```

No docblock yet.

Behavior:

- Emitter record with a world position, owning model pointer, quaternion rotation and yaw angle.

### struct Shared_Effect

```c
struct Shared_Effect
```

No docblock yet.

Behavior:

- Partial view of an effect record exposing its state word at offset 0xB4.

### struct Record

```c
struct Record
```

No docblock yet.

Behavior:

- Per-player match record exposing character id, frag tag enable, team, difficulty and display fields.

### struct PlayerCamera

```c
struct PlayerCamera
```

No docblock yet.

Behavior:

- Camera view state with key pointer, viewport rectangle, position, plane normal, blend values and colors.

### struct Shared_Body

```c
struct Shared_Body
```

No docblock yet.

Behavior:

- Partial view of a physics body exposing its kind code and ceiling height.

### struct Shared_Input

```c
struct Shared_Input
```

No docblock yet.

Behavior:

- Input record with transport words, a shadow pointer and the held and pressed button masks.

### struct Shared_Slot

```c
struct Shared_Slot
```

No docblock yet.

Behavior:

- Powerup slot with an owned flag and an action id where -1 marks the slot free.

### struct Body

```c
struct Body
```

No docblock yet.

Behavior:

- Partial view of a body record exposing its speed value at offset 0x24.

### struct Controller

```c
struct Controller
```

No docblock yet.

Behavior:

- Player controller state with raw buttons, current weapon, button mask, state code and owning actor.

### struct Ctrl

```c
struct Ctrl
```

No docblock yet.

Behavior:

- Partial view of a control record exposing one flag byte at offset 0x8F.

### struct PlayerActionPhysics

```c
struct PlayerActionPhysics
```

No docblock yet.

Behavior:

- Action-resource physics header carrying the player movement gravity, independent of allocated ribbon segments.

### struct Mode

```c
struct Mode
```

No docblock yet.

Behavior:

- Movement mode record that points to the action physics used by the player.

### struct StateInfo

```c
struct StateInfo
```

No docblock yet.

Behavior:

- State table entry with an enter callback, a timer and a state parameter.

### struct Character

```c
struct Character
```

No docblock yet.

Behavior:

- Character definition record. Holds the resource flag bits, the model scale and the per ammo type maximum counts.

### struct PakStatusProfile

```c
struct PakStatusProfile
```

No docblock yet.

Behavior:

- Controller Pak status profile with four word values, a flag byte and an eight byte name.

### struct ActorEmitterSource

```c
struct ActorEmitterSource
```

No docblock yet.

Behavior:

- Partial view of an actor used as an emitter source exposing its kind byte and flag word.

### struct PakMenuSlot

```c
struct PakMenuSlot
```

No docblock yet.

Behavior:

- Controller Pak menu slot with its controller port and the input flags used for selection.

### struct Saved

```c
struct Saved
```

No docblock yet.

Behavior:

- Saved status record with four word values, a flag, eight bytes and a checksum over the preceding 20 bytes.

### struct PlayerSavedProfileOwner

```c
struct PlayerSavedProfileOwner
```

No docblock yet.

Behavior:

- Partial view of a player owning a saved Controller Pak status profile pointer at offset 0x5D8.

## Functions

None.

---

## Related

- Uses: [cache_allocresourceblock](Include--Cache--cache_allocresourceblock), [small_records](Include--Common--small_records), [vector](Include--Common--vector), [types](Include--types)
- Used By: [collision_ray](Include--Anim--collision_ray), [voice_and_spatial_source_views](Include--Audio--voice_and_spatial_source_views), [collision_sweep_views](Include--Camera--collision_sweep_views), [fade_and_color_blend_views](Include--Camera--fade_and_color_blend_views), [actorrec](Include--Common--actorrec), [actorresourceheader](Include--Common--actorresourceheader), [ai_behaviour_types](Include--Common--ai_behaviour_types), [aiprofile](Include--Common--aiprofile), [animation](Include--Common--animation), [animation_pool](Include--Common--animation_pool), [animationtriggerdefinition](Include--Common--animationtriggerdefinition), [approachlocation](Include--Common--approachlocation), [audio_loaddecodedsamples](Include--Common--audio_loaddecodedsamples), [box_contact](Include--Common--box_contact), [breakable_hits](Include--Common--breakable_hits), [colorentry](Include--Common--colorentry), [effectcontribution](Include--Common--effectcontribution), [frag_tag_scores](Include--Common--frag_tag_scores), [frontend_video_mode](Include--Common--frontend_video_mode), [gameplay_camera](Include--Common--gameplay_camera), [gameplay_movement](Include--Common--gameplay_movement), [gameplay_transition](Include--Common--gameplay_transition), [group](Include--Common--group), [integerstate2c](Include--Common--integerstate2c), [label](Include--Common--label), [level_actor](Include--Common--level_actor), [level_input](Include--Common--level_input), [level_placement](Include--Common--level_placement), [listheader](Include--Common--listheader), [listnode](Include--Common--listnode), [lldivresult](Include--Common--lldivresult), [loadout](Include--Common--loadout), [localdecoderange](Include--Common--localdecoderange), [material_tree](Include--Common--material_tree), [menu_model_preview](Include--Common--menu_model_preview), [menu_screen_setup](Include--Common--menu_screen_setup), [model_tree_region_operations](Include--Common--model_tree_region_operations), [motion_step](Include--Common--motion_step), [mtx](Include--Common--mtx), [multiplayeroptions](Include--Common--multiplayeroptions), [name](Include--Common--name), [navigation_actor_search_views](Include--Common--navigation_actor_search_views), [navigation_graph](Include--Common--navigation_graph), [numberpadscreen](Include--Common--numberpadscreen), [obj](Include--Common--obj), [objb](Include--Common--objb), [object_instance_transform_and_render_views](Include--Common--object_instance_transform_and_render_views), [output](Include--Common--output), [packedmeshmaterial](Include--Common--packedmeshmaterial), [pak_menu](Include--Common--pak_menu), [pak_player_panel](Include--Common--pak_player_panel), [pak_profile_load](Include--Common--pak_profile_load), [pickup_entry_tables](Include--Common--pickup_entry_tables), [player_action_and_pose_views](Include--Common--player_action_and_pose_views), [player_message_menu](Include--Common--player_message_menu), [player_pool_and_inode_cache_views](Include--Common--player_pool_and_inode_cache_views), [player_score_table](Include--Common--player_score_table), [probe](Include--Common--probe), [propgeometry](Include--Common--propgeometry), [rec](Include--Common--rec), [rendersettings](Include--Common--rendersettings), [rendersortrecord](Include--Common--rendersortrecord), [respawn_menu_actor](Include--Common--respawn_menu_actor), [Include/Common/results](Include--Common--results), [resultsoptionsscreen](Include--Common--resultsoptionsscreen), [route_chase_records](Include--Common--route_chase_records), [runtime_declarations](Include--Common--runtime_declarations), [scene_switch](Include--Common--scene_switch), [selectionscreenstate](Include--Common--selectionscreenstate), [self](Include--Common--self), [shared_optionsscreen](Include--Common--shared_optionsscreen), [shared_particleinstance](Include--Common--shared_particleinstance), [shared_scratch](Include--Common--shared_scratch), [sky_layers](Include--Common--sky_layers), [snapshot_actor](Include--Common--snapshot_actor), [soundvoicepool](Include--Common--soundvoicepool), [track_spline](Include--Common--track_spline), [vector4f](Include--Common--vector4f), [virtual_pager](Include--Common--virtual_pager), [weapon_marker_and_profile_views](Include--Common--weapon_marker_and_profile_views), [widget_tree](Include--Common--widget_tree), [world](Include--Common--world), [worldsortentry](Include--Common--worldsortentry), [Include/Engine/Instance/Statinst/statinst](Include--Engine--Instance--Statinst--statinst), [gobjinst_layouts](Include--Engine--Instance--gobjinst_layouts), [polycol_tracegeometry](Include--Engine--Unicol--Polycol--polycol_tracegeometry), [attack_selectweightedattackbehavior](Include--Game--attack_selectweightedattackbehavior), [doublebits](Include--Math--doublebits), [optioneditstate](Include--Menu--optioneditstate), [pak_profile_prompt_views](Include--Menu--pak_profile_prompt_views), [playersettings](Include--Menu--playersettings), [scene_resource_preview_and_collision_views](Include--Menu--scene_resource_preview_and_collision_views), [teammenu](Include--Menu--teammenu), [track_types](Include--Menu--track_types), [animation_frame_and_ribbon_views](Include--Render--animation_frame_and_ribbon_views), [Include/Render/movingai](Include--Render--movingai), [particle_spawninterpolatedtrail](Include--Render--particle_spawninterpolatedtrail), [player_controller_reset_views](Include--Render--player_controller_reset_views), [rangenode](Include--Render--rangenode), [simple_instance_record](Include--Scene--simple_instance_record), [polytrak2_decodescalarsamples_data](Include--System--polytrak2_decodescalarsamples_data), [aim_types](Include--Weapons--aim_types), [weapon_switch_actions](Include--Weapons--weapon_switch_actions), [cbarrel](Source--Ai--cbarrel), [playerai](Source--Ai--playerai), [weaponai](Source--Ai--weaponai), [audioworld](Source--Engine--Audio--audioworld), [channel](Source--Engine--Audio--channel), [sequencer](Source--Engine--Audio--sequencer), [heap](Source--Engine--Cache--heap), [gobjinst](Source--Engine--Instance--gobjinst), [instcol](Source--Engine--Unicol--instcol), [control](Source--Engine--control), [events](Source--Engine--events), [ghot](Source--Engine--ghot), [lighting](Source--Engine--lighting), [particle](Source--Engine--particle), [rumble](Source--Engine--rumble), [Source/Engine/scene](Source--Engine--scene), [event](Source--Menu--Level--event), [identifier](Source--Menu--identifier), [dynlight](Source--Ovlgame--dynlight), [x_plus](Source--Ui--XFiles--x_plus), [multi](Source--multi)
- Related Blobs: none
