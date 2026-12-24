<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--player_item_inventory) | [Up](Home) | [Next](Include--Common--player_pool_and_inode_cache_views)

# player_join_requests

Source: `Include/Common/player_join_requests.h`

## Data

### struct PlayerJoinRequestEntry

```c
struct PlayerJoinRequestEntry
```

One pending request for a computer player, with the choices the request menu edits.

Behavior:

- Holds what is copied into a player slot when the match is seated. A negative id marks an empty request.

### struct RequestDrawPair

```c
struct RequestDrawPair
```

A pair of image values that the join request rows show for one rank.

Behavior:

- Gives the two images of a request row, looked up by the request's rank.

### struct CourseOptionsScreen

```c
struct CourseOptionsScreen
```

The course options screen, which also lists the join requests on its three rows.

Behavior:

- Holds the screen's course tree, row widgets and the selected row that the join request menus edit.

## Functions

None.

---

## Related

- Uses: [resident_event_handler](Include--Common--resident_event_handler), [runtime_declarations](Include--Common--runtime_declarations), [types](Include--types)
- Used By: [navigation_actor_search_views](Include--Common--navigation_actor_search_views), [Source/Achieve/results](Source--Achieve--results), [Source/Engine/scene](Source--Engine--scene), [equip](Source--Frontend--equip), [Source/Frontend/join](Source--Frontend--join), [Source/Frontend/match](Source--Frontend--match), [Source/Frontend/player](Source--Frontend--player), [random](Source--Frontend--random), [Source/Frontend/results](Source--Frontend--results), [course](Source--Menu--course), [Source/Menu/join](Source--Menu--join), [Source/Menu/player](Source--Menu--player), [sound](Source--Menu--sound), [Source/Ui/Smos/menu](Source--Ui--Smos--menu), [scenariosetupscreen](Source--Ui--Tsmos--Screens--scenariosetupscreen), [Source/menu](Source--menu)
- Related Blobs: none
