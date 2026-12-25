<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--level) | [Up](Home) | [Next](Include--Common--level_goal)

# level_actor

Source: `Include/Common/level_actor.h`

## Data

### struct CollisionInfo

```c
struct CollisionInfo
```

No docblock yet.

Behavior:

- Collision settings an actor moves with. Holds the collision parameter word that actor motion saves and restores.

### struct ActorCollisionResource

```c
struct ActorCollisionResource
```

No docblock yet.

Behavior:

- Collision resource of an actor. Holds the collision settings the actor moves with.

### struct LevelActor

```c
struct LevelActor
```

No docblock yet.

Behavior:

- Runtime record of one actor in the level, holding kind, team, position, rotation, model and resource keys, animation state, bounds, lighting, AI mode and update callbacks.

## Functions

None.

---

## Related

- Uses: [actor_definition](Include--Common--actor_definition), [particle_lighting](Include--Common--particle_lighting), [route_cursor](Include--Common--route_cursor), [sharedplayer](Include--Common--sharedplayer), [vector4f](Include--Common--vector4f)
- Used By: [cbarrel_layouts](Include--Ai--cbarrel_layouts), [player_updatefragtagselection](Include--Ai--player_updatefragtagselection), [collision_ray](Include--Anim--collision_ray), [aiprofile](Include--Common--aiprofile), [animation_pool](Include--Common--animation_pool), [animationtriggerdefinition](Include--Common--animationtriggerdefinition), [approachlocation](Include--Common--approachlocation), [box_contact](Include--Common--box_contact), [gameplay_movement](Include--Common--gameplay_movement), [gameplay_transition](Include--Common--gameplay_transition), [level_spawn](Include--Common--level_spawn), [navigation_actor_search_views](Include--Common--navigation_actor_search_views), [obj](Include--Common--obj), [object_instance_transform_and_render_views](Include--Common--object_instance_transform_and_render_views), [player_action_and_pose_views](Include--Common--player_action_and_pose_views), [Include/Common/results](Include--Common--results), [route_chase_records](Include--Common--route_chase_records), [runtime_declarations](Include--Common--runtime_declarations), [textlayermetrics](Include--Common--textlayermetrics), [weapon_marker_and_profile_views](Include--Common--weapon_marker_and_profile_views), [gobjinst_layouts](Include--Engine--Instance--gobjinst_layouts), [insthdr_layouts](Include--Engine--Instance--insthdr_layouts), [frontend_drawmodelpreview](Include--Frontend--frontend_drawmodelpreview), [player_menu_records](Include--Frontend--player_menu_records), [scene_resource_preview_and_collision_views](Include--Menu--scene_resource_preview_and_collision_views), [polytrak2_decodescalarsamples_data](Include--System--polytrak2_decodescalarsamples_data), [gobjinst](Source--Engine--Instance--gobjinst), [collide](Source--Engine--Unicol--collide), [instcol](Source--Engine--Unicol--instcol), [link](Source--Engine--link), [Source/Engine/scene](Source--Engine--scene)
- Related Blobs: none
