<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Render--player_controller_reset_views) | [Up](Home) | [Next](Include--Render--resident_texture_menu_views)

# rangenode

Source: `Include/Render/rangenode.h`

## Data

### struct Blast

```c
struct Blast
```

Blast radius and damage.

Behavior:

- Blast code reads the radius and the damage through this layout.

### struct ParamsEventsStartActorEmitter

```c
struct ParamsEventsStartActorEmitter
```

Parameters of the actor emitter start event.

Behavior:

- The emitter start reads the value, angle and scale from this record.

### struct EventCounterParameters

```c
struct EventCounterParameters
```

Parameters of the event counter.

Behavior:

- The event counter reads the half value, the value and the team from this record.

### struct Filter

```c
struct Filter
```

Filter with a type and a mask.

Behavior:

- Event code reads the type and the mask of the filter through this layout.

### struct Inner

```c
struct Inner
```

Inner object that holds a resource.

Behavior:

- The emitter start reaches the resource of the inner object through this layout.

### struct ContextEventsStartActorEmitter

```c
struct ContextEventsStartActorEmitter
```

Context of the actor emitter start event.

Behavior:

- The emitter start reaches the inner object through this layout.

## Functions

None.

---

## Related

- Uses: [aiprofile](Include--Common--aiprofile), [animation_pool](Include--Common--animation_pool), [audio_voice_allocation](Include--Common--audio_voice_allocation), [geometry_blend_and_instance_views](Include--Common--geometry_blend_and_instance_views), [resident_event_handler](Include--Common--resident_event_handler), [Include/Common/results](Include--Common--results), [sharedplayer](Include--Common--sharedplayer), [types](Include--types)
- Used By: [polycol_tracegeometry](Include--Engine--Unicol--Polycol--polycol_tracegeometry), [portal](Source--Ai--Nav--portal), [cteamselect](Source--Ai--cteamselect), [nav](Source--Ai--nav), [playerai](Source--Ai--playerai), [Source/Ai/weapon](Source--Ai--weapon), [camera](Source--Camera--camera), [BitArray](Source--Engine--Anim--BitArray), [RAXPlayer](Source--Engine--Audio--RAXPlayer), [instcol](Source--Engine--Unicol--instcol), [events](Source--Engine--events), [gdynlight](Source--Engine--gdynlight), [geometry](Source--Engine--geometry), [link](Source--Engine--link), [mattable](Source--Engine--mattable), [particle](Source--Engine--particle), [visdata_decoderegiongrid](Source--Engine--visdata_decoderegiongrid), [volume](Source--Engine--volume), [Source/Frontend/join](Source--Frontend--join), [Source/Frontend/menu](Source--Frontend--menu), [menu_image](Source--Frontend--menu_image), [menuimage](Source--Frontend--menuimage), [pakprofile](Source--Frontend--pakprofile), [Source/Frontend/player](Source--Frontend--player), [playercount](Source--Frontend--playercount), [Source/Frontend/results](Source--Frontend--results), [playerstate](Source--Menu--Misc--playerstate), [Source/Menu/character](Source--Menu--character), [encoded](Source--Menu--encoded), [Source/Menu/player](Source--Menu--player), [sound](Source--Menu--sound), [Source/Ovlgame/scene](Source--Ovlgame--scene), [N64_Eng](Source--Ui--Quag--N64_Eng), [pakinterfacescreen](Source--Ui--Tsmos--Screens--pakinterfacescreen), [scenariosetupscreen](Source--Ui--Tsmos--Screens--scenariosetupscreen), [smp_button](Source--Ui--Tsmos--Smp--smp_button), [smp_flicker](Source--Ui--Tsmos--Smp--smp_flicker), [smp_list](Source--Ui--Tsmos--Smp--smp_list), [smp_slider](Source--Ui--Tsmos--Smp--smp_slider), [Source/frontend](Source--frontend), [itemmenu](Source--itemmenu), [Source/menu](Source--menu)
- Related Blobs: none
