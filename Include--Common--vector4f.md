<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--vector) | [Up](Home) | [Next](Include--Common--virtual_pager)

# vector4f

Source: `Include/Common/vector4f.h`

## Data

### struct CQuatern_t

```c
struct CQuatern_t
```

No docblock yet.

Behavior:

- Quaternion with x, y, z and w float components.

### struct Hook

```c
struct Hook
```

No docblock yet.

Behavior:

- Hook record holding a callback function pointer that takes two opaque arguments, located at offset 0x8.

### struct WeaponFireState

```c
struct WeaponFireState
```

No docblock yet.

Behavior:

- Weapon firing state with animation table, trigger mode, queued action, charge, spin, cooldown and remaining rounds.

### struct FloatOrWord

```c
struct FloatOrWord
```

No docblock yet.

Behavior:

- Four byte value read either as a float or as a signed word.

### struct SettingsE

```c
struct SettingsE
```

No docblock yet.

Behavior:

- Partial view of a settings block exposing the player count byte at offset 0xD.

### struct SliderStepRecord

```c
struct SliderStepRecord
```

No docblock yet.

Behavior:

- Partial view of a slider step record exposing its active state at offset 0x54.

### struct Info

```c
struct Info
```

No docblock yet.

Behavior:

- Twenty byte effect info record followed by a waypoint response scale at offset 0x14.

### struct Shared_Actor

```c
struct Shared_Actor
```

No docblock yet.

Behavior:

- Actor record with color, subtype, variant pointer, action, weapon flags, six effect infos and an entity pointer.

### struct WeaponActionRecord

```c
struct WeaponActionRecord
```

No docblock yet.

Behavior:

- Weapon action record holding a 16-bit action code and padding to 0x18 bytes.

### struct Owner

```c
struct Owner
```

No docblock yet.

Behavior:

- Owner transform record with position, track pointer, scale, orientation quaternion, heading and a transform matrix.

## Functions

None.

---

## Related

- Uses: [mtx](Include--Common--mtx), [sharedplayer](Include--Common--sharedplayer), [types](Include--types)
- Used By: [collision_ray](Include--Anim--collision_ray), [ai_behaviour_types](Include--Common--ai_behaviour_types), [aiprofile](Include--Common--aiprofile), [animationtriggerdefinition](Include--Common--animationtriggerdefinition), [breakable_hits](Include--Common--breakable_hits), [effectcontribution](Include--Common--effectcontribution), [frag_tag_scores](Include--Common--frag_tag_scores), [gameplay_camera](Include--Common--gameplay_camera), [level_actor](Include--Common--level_actor), [material_tree](Include--Common--material_tree), [model_instance](Include--Common--model_instance), [multiplayeroptions](Include--Common--multiplayeroptions), [navigation_actor_search_views](Include--Common--navigation_actor_search_views), [obj](Include--Common--obj), [objb](Include--Common--objb), [object_instance_transform_and_render_views](Include--Common--object_instance_transform_and_render_views), [pickup_entry_tables](Include--Common--pickup_entry_tables), [rec](Include--Common--rec), [runtime_declarations](Include--Common--runtime_declarations), [scene_switch](Include--Common--scene_switch), [shared_particleinstance](Include--Common--shared_particleinstance), [weapon_marker_and_profile_views](Include--Common--weapon_marker_and_profile_views), [polycol_tracegeometry](Include--Engine--Unicol--Polycol--polycol_tracegeometry), [events_layouts](Include--Engine--events_layouts), [pak_profile_prompt_views](Include--Menu--pak_profile_prompt_views), [teammenu](Include--Menu--teammenu), [track_types](Include--Menu--track_types), [player_controller_reset_views](Include--Render--player_controller_reset_views), [aim_types](Include--Weapons--aim_types), [playerai](Source--Ai--playerai), [weaponai](Source--Ai--weaponai), [audioworld](Source--Engine--Audio--audioworld), [sequencer](Source--Engine--Audio--sequencer), [Source/Engine/Cache/cache](Source--Engine--Cache--cache), [heap](Source--Engine--Cache--heap), [gobjinst](Source--Engine--Instance--gobjinst), [events](Source--Engine--events), [ghot](Source--Engine--ghot), [gregion](Source--Engine--gregion), [link](Source--Engine--link), [Source/Engine/session](Source--Engine--session), [ovlgame](Source--ovlgame)
- Related Blobs: none
