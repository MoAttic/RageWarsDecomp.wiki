<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--player_item_inventory) | [Up](Home) | [Next](Include--Common--player_pool_and_inode_cache_views)

# player_join_requests

Source: `Include/Common/player_join_requests.h`

## Data

### struct PlayerJoinRequestEntry

```c
struct PlayerJoinRequestEntry
```

No docblock yet.

Behavior:

- Holds one pending join request with its id, variant words and a short name string.

### struct RequestDrawScreen

```c
struct RequestDrawScreen
```

No docblock yet.

Behavior:

- Holds the join request draw screen with its three root nodes, the selected row, a timer and a row count.

### struct RequestDrawPair

```c
struct RequestDrawPair
```

No docblock yet.

Behavior:

- Pairs two model indices that the join request draw code looks up together.

### struct CourseOptionsScreen

```c
struct CourseOptionsScreen
```

No docblock yet.

Behavior:

- Holds the course options screen with its course tree handle, mode, three option rows, selected row, timer and step.

## Functions

None.

---

## Related

- Uses: [resident_event_handler](Include--Common--resident_event_handler), [runtime_declarations](Include--Common--runtime_declarations), [types](Include--types)
- Used By: [navigation_actor_search_views](Include--Common--navigation_actor_search_views), [Source/Achieve/results](Source--Achieve--results), [Source/Engine/scene](Source--Engine--scene), [equip](Source--Frontend--equip), [Source/Frontend/join](Source--Frontend--join), [Source/Frontend/match](Source--Frontend--match), [Source/Frontend/player](Source--Frontend--player), [random](Source--Frontend--random), [Source/Frontend/results](Source--Frontend--results), [course](Source--Menu--course), [Source/Menu/join](Source--Menu--join), [Source/Menu/player](Source--Menu--player), [sound](Source--Menu--sound), [Source/Ui/Smos/menu](Source--Ui--Smos--menu), [scenariosetupscreen](Source--Ui--Tsmos--Screens--scenariosetupscreen), [Source/menu](Source--menu)
- Related Blobs: none
