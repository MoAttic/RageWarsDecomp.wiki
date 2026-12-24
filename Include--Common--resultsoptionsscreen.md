<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--results_text) | [Up](Home) | [Next](Include--Common--rg)

# resultsoptionsscreen

Source: `Include/Common/resultsoptionsscreen.h`

## Data

### struct ResultsOptionsScreen

```c
struct ResultsOptionsScreen
```

No docblock yet.

Behavior:

- State of the results options screen that holds its two sliding panels, focus item, heading and time text and banner blink timers.

### struct PlayerSettingsOptionRow

```c
struct PlayerSettingsOptionRow
```

No docblock yet.

Behavior:

- Row of the player settings options that stores a portrait image id and per-slot scale, distance, position and light values.

### struct Pair

```c
struct Pair
```

No docblock yet.

Behavior:

- Record of two 32-bit values followed by a third word that can be read as one id or as a high and low halfword pair.

### struct ResultsOptionEntry

```c
struct ResultsOptionEntry
```

No docblock yet.

Behavior:

- One 28-byte unlock node of the trial catalogue that stores an id and two linked values.

### struct TableFrontendMarkLinkedTrialsAvailable

```c
struct TableFrontendMarkLinkedTrialsAvailable
```

No docblock yet.

Behavior:

- Link table row that lists the first trial and up to three follow-up trials that become available together.

### struct RecordFrontendFillTrialPresetWeaponRows

```c
struct RecordFrontendFillTrialPresetWeaponRows
```

No docblock yet.

Behavior:

- Trial preset record whose eight halfword items supply the weapon rows that the frontend fills in.

## Functions

None.

---

## Related

- Uses: [runtime_declarations](Include--Common--runtime_declarations), [sharedplayer](Include--Common--sharedplayer), [Include/Frontend/frontend](Include--Frontend--frontend), [types](Include--types)
- Used By: [navigation_actor_search_views](Include--Common--navigation_actor_search_views), [runtime_declarations](Include--Common--runtime_declarations), [archivedata](Include--Frontend--archivedata)
- Related Blobs: none
