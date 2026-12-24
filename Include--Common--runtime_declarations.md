<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--route_cursor) | [Up](Home) | [Next](Include--Common--scene_switch)

# runtime_declarations

Source: `Include/Common/runtime_declarations.h`

## Data

### struct PackedGameOptions

```c
struct PackedGameOptions
```

No docblock yet.

Behavior:

- Packed game option value readable as a big endian halfword or as two bytes, followed by its saturated HUD sprite mode.

### struct ALDelayAudioSetEffectParameter

```c
struct ALDelayAudioSetEffectParameter
```

No docblock yet.

Behavior:

- Delay effect state of the audio library that holds input and output offsets, feedforward and feedback coefficients, gain and resampler values.

### struct ALEnvMixer_s

```c
struct ALEnvMixer_s
```

No docblock yet.

Behavior:

- Envelope mixer filter of the audio library that holds pan, volume, dry and wet amounts and left and right volume ramps.

### struct ALSeqPlayer88

```c
struct ALSeqPlayer88
```

No docblock yet.

Behavior:

- Sequence player of the audio library that holds the target sequence, bank, tempo, playback state, channel mask, volume and event queue.

### struct ALSoundStatehandleEvent

```c
struct ALSoundStatehandleEvent
```

No docblock yet.

Behavior:

- Per-sound state of the sound player that holds the voice, sound, priority, pitch, state, volume, pan and effects mix.

### struct ALSndpEventhandleEvent

```c
struct ALSndpEventhandleEvent
```

No docblock yet.

Behavior:

- Sound player event message that is read as a generic event or as a typed event carrying a sound state and an optional value.

### struct Angles

```c
struct Angles
```

No docblock yet.

Behavior:

- Turning state that stores a heading, a pitch, a target angle and the number of steps left to reach it.

### struct VoicePitchAngles

```c
struct VoicePitchAngles
```

No docblock yet.

Behavior:

- Voice pitch turning state that stores a heading, a pitch, a target angle, the steps left and a start delay.

### struct Attachment

```c
struct Attachment
```

No docblock yet.

Behavior:

- Attachment record that stores a type, a position offset and the resource manager parameters of the attached item.

### struct Binding

```c
struct Binding
```

No docblock yet.

Behavior:

- Menu binding that holds a value type and the storage accessor function of the bound setting.

### struct VoicePitchChannelContext

```c
struct VoicePitchChannelContext
```

No docblock yet.

Behavior:

- Audio context view for voice pitch updates that exposes the channel array, sixteen slot ids and the current frame.

### struct SoundDescriptor

```c
struct SoundDescriptor
```

No docblock yet.

Behavior:

- Description of one sound that holds its group, sample, priority, mode, flags, pitch preset and a yaw, X and Y position.

### struct Source110

```c
struct Source110
```

No docblock yet.

Behavior:

- Actor state source view that exposes velocity, flags, limit, current and previous state, counter and the state change markers.

### struct Dest

```c
struct Dest
```

No docblock yet.

Behavior:

- Runtime state of a spawned actor that holds health, level, state machine fields, positions, timers, callbacks and fire controls.

### struct StateEntry

```c
struct StateEntry
```

No docblock yet.

Behavior:

- Entry of an actor state table that holds the state id, enter and update callbacks, a scale, a threshold and flags.

### struct ActorStateTable

```c
struct ActorStateTable
```

No docblock yet.

Behavior:

- Linked table of actor StateEntry records that points at the next table in the chain.

### struct EffectTarget

```c
struct EffectTarget
```

No docblock yet.

Behavior:

- Target of an effect that holds the actor pointer, a position, a matrix index and the victim team.

### struct EffectEventsSpawnAttachedEffect

```c
struct EffectEventsSpawnAttachedEffect
```

No docblock yet.

Behavior:

- Partial actor view used when spawning an attached effect that exposes scale, target, offset and a child link.

### struct EntryOvlSceneDispatchAndRecycleQueuedTriggers

```c
struct EntryOvlSceneDispatchAndRecycleQueuedTriggers
```

No docblock yet.

Behavior:

- Node of the queued scene trigger list that holds a link to the next node and a trigger handle.

### struct ParticleEffectRelocationSlot

```c
struct ParticleEffectRelocationSlot
```

No docblock yet.

Behavior:

- Slot of the particle effect relocation table that holds the item pointer to relocate.

### struct GameLocalizationState

```c
struct GameLocalizationState
```

No docblock yet.

Behavior:

- Partial game settings view that exposes the language byte at offset 0x581.

### struct GlobalsMenuSetOptionsSceneSelection

```c
struct GlobalsMenuSetOptionsSceneSelection
```

No docblock yet.

Behavior:

- Scene selection view that holds the gameplay camera used for particle matrices and the view width and height.

### struct Piece

```c
struct Piece
```

No docblock yet.

Behavior:

- Model piece record that holds a tag and the relocated offsets from 0x18 to 0x38.

### struct HudCue

```c
struct HudCue
```

No docblock yet.

Behavior:

- HUD sound cue state that holds a handle, an ambient id, two cue ids and a state word.

### struct Init

```c
struct Init
```

No docblock yet.

Behavior:

- Placement record that holds an id, a position, a radius, a kind, an index, flags, a model id and an angle.

### struct TrackOpacityKey

```c
struct TrackOpacityKey
```

No docblock yet.

Behavior:

- Keyframe of a track opacity curve that holds an opacity value and its time.

### struct ListScreenItem

```c
struct ListScreenItem
```

No docblock yet.

Behavior:

- Partial list screen widget view that exposes its alpha, X position and width.

### struct ListScreenModel

```c
struct ListScreenModel
```

No docblock yet.

Behavior:

- Opaque 192-byte model slot of the list screen.

### struct ListScreenScreen

```c
struct ListScreenScreen
```

No docblock yet.

Behavior:

- State of the list screen that holds five model slots, left and right item lists, a countdown, a category and the current selection.

### struct Variable

```c
struct Variable
```

No docblock yet.

Behavior:

- Typed menu variable that holds a value type, a minimum, a maximum, a step and the accessor function.

### struct ModelPreviewRow

```c
struct ModelPreviewRow
```

No docblock yet.

Behavior:

- Row of the model preview that holds a model id, a state, a fade value, hold ticks and an image id.

### struct ModelPreviewScreen

```c
struct ModelPreviewScreen
```

No docblock yet.

Behavior:

- Model preview screen state that is read either as the cursor, window and stat text fields or as the model workspace at offset 0xC8.

### struct VoicePitchMotion

```c
struct VoicePitchMotion
```

No docblock yet.

Behavior:

- Partial actor motion view for voice pitch updates that exposes the heading and a pitch factor.

### struct CacheEvictionNode

```c
struct CacheEvictionNode
```

No docblock yet.

Behavior:

- Node of the cache eviction list that holds a start and end address, flags, the last use tick and a next link.

### struct PickupGoalAvailabilityNode

```c
struct PickupGoalAvailabilityNode
```

No docblock yet.

Behavior:

- Pickup goal node that holds an id and a kind byte used to test availability.

### struct OptionsOpenItem

```c
struct OptionsOpenItem
```

No docblock yet.

Behavior:

- Partial options menu item view that exposes its color halfword at offset 0x1A.

### struct OptionsOpenScreen

```c
struct OptionsOpenScreen
```

No docblock yet.

Behavior:

- State of the options open screen that holds the title, list, window, four buttons, cursor item, mode and open and full flags.

### struct PakNotesMenu

```c
struct PakNotesMenu
```

No docblock yet.

Behavior:

- Controller Pak notes menu view that exposes the note item list and the owning Pak menu slot.

### struct PakStatusPakSaveMenu

```c
struct PakStatusPakSaveMenu
```

No docblock yet.

Behavior:

- Controller Pak save menu view that exposes the status text, the player and the Pak menu slot.

### struct VoiceVolumeParameters

```c
struct VoiceVolumeParameters
```

No docblock yet.

Behavior:

- Partial voice parameter block that exposes the pan value at offset 0x18.

### struct PatrolBot

```c
struct PatrolBot
```

No docblock yet.

Behavior:

- Patrol view of a bot that exposes the current node, goal, route and position along the route.

### struct PatrolPlayer

```c
struct PatrolPlayer
```

No docblock yet.

Behavior:

- Patrol view of a player that reaches the controlling PatrolBot at offset 0x1454.

### struct PatrolActor

```c
struct PatrolActor
```

No docblock yet.

Behavior:

- Patrol view of an actor that reaches its PatrolPlayer at offset 0x1D8.

### struct Plan

```c
struct Plan
```

No docblock yet.

Behavior:

- Bot plan record that holds the aim target flag, current and approach targets, collision mask, aim yaw and height, route cursor and position.

### struct PlayerList

```c
struct PlayerList
```

No docblock yet.

Behavior:

- List of players that holds a handle array, the player array pointer and the player count.

### struct PlayerRankInner

```c
struct PlayerRankInner
```

No docblock yet.

Behavior:

- Rank display record that exposes the text array pointer at offset 0x10.

### struct SoundPlayerSlot

```c
struct SoundPlayerSlot
```

No docblock yet.

Behavior:

- Slot of the sound player that holds its owner, state, value, timer, amount and flags.

### struct SoundPlayerSlotPool

```c
struct SoundPlayerSlotPool
```

No docblock yet.

Behavior:

- Pool of sound player slots that exposes the slot array pointer and the slot count.

### struct ResultsHeadingName

```c
struct ResultsHeadingName
```

No docblock yet.

Behavior:

- Name record of the results heading that holds a pointer to the name text.

### struct ResultsHeadingCharacter

```c
struct ResultsHeadingCharacter
```

No docblock yet.

Behavior:

- Character record of the results heading that points at the ResultsHeadingName shown for it.

### struct ResultsHeadingStage

```c
struct ResultsHeadingStage
```

No docblock yet.

Behavior:

- Stage record of the results heading that exposes the time byte at offset 0x24.

### struct Selection

```c
struct Selection
```

No docblock yet.

Behavior:

- Partial menu state view that exposes the selected stage, the current selection and the match count.

### struct Shared_AnimState

```c
struct Shared_AnimState
```

No docblock yet.

Behavior:

- Animation state view that exposes the active flag byte at offset 0xB.

### struct Shared_GlobalFlowState

```c
struct Shared_GlobalFlowState
```

No docblock yet.

Behavior:

- Global flow state that holds the scene transition and reset words, an active flag and a count.

### struct Shared_GlobalRuntimeState

```c
struct Shared_GlobalRuntimeState
```

No docblock yet.

Behavior:

- Global runtime state that exposes the actor list, message context, localization, frozen flag and flow state.

### struct Shared_PosePartEntry

```c
struct Shared_PosePartEntry
```

No docblock yet.

Behavior:

- Pose part table entry at offset 0x64 that packs the parent index, kind, phase, still and sway fields in one word.

### struct Shared_PosePartTable

```c
struct Shared_PosePartTable
```

No docblock yet.

Behavior:

- Variable length table of pose parts that stores an entry stride and count followed by the entry data.

### struct Shared_PoseModel

```c
struct Shared_PoseModel
```

No docblock yet.

Behavior:

- Pose model view that exposes the model kind and its vertical offset.

### struct Shared_PosePart

```c
struct Shared_PosePart
```

No docblock yet.

Behavior:

- Pose part state that holds the effect part mask, the twist step, four twist joints and the twist axis.

### struct Shared_PoseWorld

```c
struct Shared_PoseWorld
```

No docblock yet.

Behavior:

- Pose world view that exposes the impact twist pending flag and the world scale.

### struct Shared_PoseActor

```c
struct Shared_PoseActor
```

No docblock yet.

Behavior:

- Actor view used for posing that holds position, model, matrix, bone data, two animation states, pose part, world link and pose callback.

### struct Shared_PoseContext

```c
struct Shared_PoseContext
```

No docblock yet.

Behavior:

- Context passed to a pose callback that links the current part, actor, matrix, part table, model pack and both animation states.

### struct SlotDialog

```c
struct SlotDialog
```

No docblock yet.

Behavior:

- State of a slot dialog that holds its root and main widgets, prompt, elapsed time, state, ready flag and message text.

### struct StateMenuSetOptionsSceneSelection

```c
struct StateMenuSetOptionsSceneSelection
```

No docblock yet.

Behavior:

- Menu state view that exposes four option words starting at offset 0x108.

### struct PlayerCountScreenState

```c
struct PlayerCountScreenState
```

No docblock yet.

Behavior:

- State of the player count screen that holds the menu, button, window, delay, target, text and chosen value.

### struct StyleNextState

```c
struct StyleNextState
```

No docblock yet.

Behavior:

- Style menu state that holds an item, a label pointer and the label text that follows.

### struct TargetSelectionObj

```c
struct TargetSelectionObj
```

No docblock yet.

Behavior:

- Actor view used for target selection that exposes position, flags, owner, slot record, active flag and status.

### struct TextBoundsDescriptor

```c
struct TextBoundsDescriptor
```

No docblock yet.

Behavior:

- Text descriptor view that exposes the list context key pointer at offset 0x44.

### struct CItemInfo_t

```c
struct CItemInfo_t
```

No docblock yet.

Behavior:

- Layout info of a text item that holds the entry index, size, X and Y scale and the left, right, top and bottom bounds.

### struct TextBoundsHandlers

```c
struct TextBoundsHandlers
```

No docblock yet.

Behavior:

- Handler table of a text item that exposes the draw callback at offset 0x14.

### struct TextBoundsText

```c
struct TextBoundsText
```

No docblock yet.

Behavior:

- Text item whose value, mode, flags, screen position, string pointer, handlers, spacing and descriptor are used to measure its bounds.

### struct _Pft

```c
struct _Pft
```

No docblock yet.

Behavior:

- Printf formatting state of the C library that holds the value, string pointer, digit and zero counters, precision, width and flags.

### struct du

```c
struct du
```

No docblock yet.

Behavior:

- Overlay that reads a double as its high and low 32-bit words.

### struct fu

```c
struct fu
```

No docblock yet.

Behavior:

- Overlay that reads a float as its raw 32-bit integer bits.

### struct SelectedLevelLabelItem

```c
struct SelectedLevelLabelItem
```

No docblock yet.

Behavior:

- Label item view that exposes the pointer to the selected level value at offset 0x14.

## Functions

None.

---

## Related

- Uses: [aiprofile](Include--Common--aiprofile), [albank_s](Include--Common--albank_s), [alparam_s](Include--Common--alparam_s), [archive_chunk_images](Include--Common--archive_chunk_images), [audio_context](Include--Common--audio_context), [audio_effect_chain](Include--Common--audio_effect_chain), [audio_initialize](Include--Common--audio_initialize), [audio_loaddecodedsamples](Include--Common--audio_loaddecodedsamples), [cartridgereadworker](Include--Common--cartridgereadworker), [ccollisioninfo2_t](Include--Common--ccollisioninfo2_t), [characterselectionroot](Include--Common--characterselectionroot), [cheatcode](Include--Common--cheatcode), [colorentry](Include--Common--colorentry), [ctx](Include--Common--ctx), [frontend_video_mode](Include--Common--frontend_video_mode), [gameplay_camera](Include--Common--gameplay_camera), [geometry_blend_and_instance_views](Include--Common--geometry_blend_and_instance_views), [group](Include--Common--group), [hud_effects](Include--Common--hud_effects), [label](Include--Common--label), [legacy_collision_actor](Include--Common--legacy_collision_actor), [level_actor](Include--Common--level_actor), [lightdata](Include--Common--lightdata), [loadout](Include--Common--loadout), [manager](Include--Common--manager), [match_settings](Include--Common--match_settings), [memory_stream_buffer](Include--Common--memory_stream_buffer), [menu_model_preview](Include--Common--menu_model_preview), [menu_screen_elements](Include--Common--menu_screen_elements), [mtx](Include--Common--mtx), [multiplayeroptions](Include--Common--multiplayeroptions), [note_state](Include--Common--note_state), [objb](Include--Common--objb), [object_instance_transform_and_render_views](Include--Common--object_instance_transform_and_render_views), [osviscale](Include--Common--osviscale), [pak_menu](Include--Common--pak_menu), [particle_lighting](Include--Common--particle_lighting), [player_item_inventory](Include--Common--player_item_inventory), [player_message_menu](Include--Common--player_message_menu), [resident_event_handler](Include--Common--resident_event_handler), [Include/Common/results](Include--Common--results), [resultsoptionsscreen](Include--Common--resultsoptionsscreen), [round_session](Include--Common--round_session), [session_state](Include--Common--session_state), [shared_particleinstance](Include--Common--shared_particleinstance), [sharedplayer](Include--Common--sharedplayer), [small_records](Include--Common--small_records), [soundvoicepool](Include--Common--soundvoicepool), [texture](Include--Common--texture), [vector4f](Include--Common--vector4f), [virtual_pager](Include--Common--virtual_pager), [weapon_unlock_presets](Include--Common--weapon_unlock_presets), [widget_tree](Include--Common--widget_tree), [worldsortentry](Include--Common--worldsortentry), [weapon_fire_state_table](Include--Data--WeaponCallbacks--weapon_fire_state_table), [rom_callback_word](Include--Data--rom_callback_word), [scene_emac_text](Include--Engine--scene_emac_text), [Include/Frontend/frontend](Include--Frontend--frontend), [frontend_address_symbols](Include--Frontend--frontend_address_symbols), [player_menu_records](Include--Frontend--player_menu_records), [screen](Include--Frontend--screen), [bound](Include--Menu--bound), [frame_sequence](Include--Menu--frame_sequence), [option_and_text_layer_views](Include--Menu--option_and_text_layer_views), [pak_profile_prompt_views](Include--Menu--pak_profile_prompt_views), [pak_prompt_lines](Include--Menu--pak_prompt_lines), [playersettings](Include--Menu--playersettings), [material_color_and_fog_views](Include--Render--material_color_and_fog_views), [archive_image_records](Include--Texture--archive_image_records), [types](Include--types), [onscrn](Source--onscrn)
- Used By: [shared_pickupgoalnode](Include--Ai--shared_pickupgoalnode), [externs](Include--Audio--externs), [list_and_channel_views](Include--Audio--list_and_channel_views), [voice_and_spatial_source_views](Include--Audio--voice_and_spatial_source_views), [actorresourceheader](Include--Common--actorresourceheader), [alauxbus_s](Include--Common--alauxbus_s), [albank_s](Include--Common--albank_s), [alsequenceplayer](Include--Common--alsequenceplayer), [animation](Include--Common--animation), [animation_pool](Include--Common--animation_pool), [approachlocation](Include--Common--approachlocation), [archive_chunk_images](Include--Common--archive_chunk_images), [audio_initialize](Include--Common--audio_initialize), [audio_loaddecodedsamples](Include--Common--audio_loaddecodedsamples), [audio_voice_allocation](Include--Common--audio_voice_allocation), [cartridgereadworker](Include--Common--cartridgereadworker), [compressed_sequence_and_event_views](Include--Common--compressed_sequence_and_event_views), [contreadformat](Include--Common--contreadformat), [ctx](Include--Common--ctx), [display](Include--Common--display), [gameplay_reactions](Include--Common--gameplay_reactions), [geometry_blend_and_instance_views](Include--Common--geometry_blend_and_instance_views), [group](Include--Common--group), [listheader](Include--Common--listheader), [listnode](Include--Common--listnode), [lldivresult](Include--Common--lldivresult), [loadout](Include--Common--loadout), [localdecoderange](Include--Common--localdecoderange), [manager](Include--Common--manager), [match_settings](Include--Common--match_settings), [menu_options_and_results](Include--Common--menu_options_and_results), [menu_ui_providers](Include--Common--menu_ui_providers), [menulistscreen](Include--Common--menulistscreen), [name](Include--Common--name), [navigation_actor_search_views](Include--Common--navigation_actor_search_views), [note_state](Include--Common--note_state), [numberpadscreen](Include--Common--numberpadscreen), [obj](Include--Common--obj), [object_instance_transform_and_render_views](Include--Common--object_instance_transform_and_render_views), [output](Include--Common--output), [pak_menu](Include--Common--pak_menu), [pak_player_panel](Include--Common--pak_player_panel), [pak_save_text](Include--Common--pak_save_text), [pakqueuestate](Include--Common--pakqueuestate), [player_action_and_pose_views](Include--Common--player_action_and_pose_views), [player_join_requests](Include--Common--player_join_requests), [player_pool_and_inode_cache_views](Include--Common--player_pool_and_inode_cache_views), [player_score_table](Include--Common--player_score_table), [propgeometry](Include--Common--propgeometry), [rec](Include--Common--rec), [rectangle_draw](Include--Common--rectangle_draw), [residentstate](Include--Common--residentstate), [resultsoptionsscreen](Include--Common--resultsoptionsscreen), [round_session](Include--Common--round_session), [scene_switch](Include--Common--scene_switch), [shared_menuselection](Include--Common--shared_menuselection), [shared_optionsscreen](Include--Common--shared_optionsscreen), [snapshot_actor](Include--Common--snapshot_actor), [sound_player_parameter_events](Include--Common--sound_player_parameter_events), [soundvoicepool](Include--Common--soundvoicepool), [Include/Common/stream](Include--Common--stream), [texture](Include--Common--texture), [texture_request](Include--Common--texture_request), [track_spline](Include--Common--track_spline), [trigger_and_float_value_operations](Include--Common--trigger_and_float_value_operations), [weapon_marker_and_profile_views](Include--Common--weapon_marker_and_profile_views), [widget_texture_retention](Include--Common--widget_texture_retention), [Include/Engine/Instance/Statinst/statinst](Include--Engine--Instance--Statinst--statinst), [polycol_tracegeometry](Include--Engine--Unicol--Polycol--polycol_tracegeometry), [archivedata](Include--Frontend--archivedata), [frontend_address_symbols](Include--Frontend--frontend_address_symbols), [game_options_labels](Include--Frontend--game_options_labels), [layout](Include--Frontend--layout), [attack_selectweightedattackbehavior](Include--Game--attack_selectweightedattackbehavior), [player_updatefragtagselection_data](Include--Gfx--player_updatefragtagselection_data), [controller_request](Include--Io--controller_request), [shared_widgetide](Include--Math--shared_widgetide), [handle_unlocked_level_selection_body](Include--Menu--handle_unlocked_level_selection_body), [image_and_display_command_views](Include--Menu--image_and_display_command_views), [menu_item_views](Include--Menu--menu_item_views), [scroll](Include--Menu--scroll), [teammenu](Include--Menu--teammenu), [scene_dispatchandrecyclequeuedtriggers](Include--Ovlgame--scene_dispatchandrecyclequeuedtriggers), [engine_data_source](Include--System--engine_data_source), [polytrak2_decodescalarsamples_data](Include--System--polytrak2_decodescalarsamples_data), [timed_effect_and_item_menu_views](Include--System--timed_effect_and_item_menu_views), [cache_recycleloadrequest](Include--Texture--cache_recycleloadrequest), [cartridge_dma_and_audio_timing_views](Include--Texture--cartridge_dma_and_audio_timing_views), [stdarg](Include--stdarg), [cbarrel](Source--Ai--cbarrel), [cteamselect](Source--Ai--cteamselect), [common](Source--Data--common), [decoder](Source--Engine--Audio--decoder), [sequencer](Source--Engine--Audio--sequencer), [Source/Engine/Cache/cache](Source--Engine--Cache--cache), [heap](Source--Engine--Cache--heap), [simpinst](Source--Engine--Instance--simpinst), [PLTFMCOL](Source--Engine--Unicol--PLTFMCOL), [polycol](Source--Engine--Unicol--polycol), [bit_reader](Source--Engine--bit_reader), [control](Source--Engine--control), [events](Source--Engine--events), [geometry](Source--Engine--geometry), [lighting](Source--Engine--lighting), [link](Source--Engine--link), [particle](Source--Engine--particle), [rumble](Source--Engine--rumble), [Source/Engine/scene](Source--Engine--scene), [trigger_links](Source--Engine--trigger_links), [focus](Source--Frontend--focus), [playercount](Source--Frontend--playercount), [batch](Source--Menu--Items--batch), [items_preparemenureturneux](Source--Menu--Items--items_preparemenureturneux), [button](Source--Menu--Pak--button), [unlocklist](Source--Menu--unlocklist), [E_SMem](Source--Ui--Quag--E_SMem), [scenariosetupscreen](Source--Ui--Tsmos--Screens--scenariosetupscreen), [initfrontendmenus](Source--Ui--Tsmos--initfrontendmenus), [tsmos_initializeeuropeanfrontend](Source--Ui--Tsmos--tsmos_initializeeuropeanfrontend), [ovlgame](Source--ovlgame)
- Related Blobs: none
