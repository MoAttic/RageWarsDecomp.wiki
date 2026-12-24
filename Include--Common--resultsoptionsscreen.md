<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--results_text) | [Up](Home) | [Next](Include--Common--rg)

# resultsoptionsscreen

Source: `Include/Common/resultsoptionsscreen.h`

## Data

### struct ResultsOptionsScreen

```c
struct ResultsOptionsScreen
```

The results options screen, with its preview panels, sliding side panels, cursor, text buffers and banner state.

Behavior:

- Holds everything the trial catalogue screen animates and edits between its creation and release.

### struct PlayerSettingsOptionRow

```c
struct PlayerSettingsOptionRow
```

The portrait record of one character, 0x70 bytes, with its preview placement for each of four players.

Behavior:

- Gives a preview its portrait image and each player its scale, distance, position and light values.

### struct Pair

```c
struct Pair
```

Two 32-bit values followed by a third word that reads as one id or as two halfwords.

Behavior:

- Carries a keyed value pair whose third word callers MAY read whole or by half.

### struct ResultsOptionEntry

```c
struct ResultsOptionEntry
```

One 28 byte node of the trial catalogue, with its widget id and stage selection.

Behavior:

- Maps a catalogue cursor position to its widget and to the stage it selects.

### struct TableFrontendMarkLinkedTrialsAvailable

```c
struct TableFrontendMarkLinkedTrialsAvailable
```

A link table row that lists the first trial and up to three follow-up trials that unlock together.

Behavior:

- Tells which trials become available when the first one is finished.

### struct RecordFrontendFillTrialPresetWeaponRows

```c
struct RecordFrontendFillTrialPresetWeaponRows
```

The level data preset of a trial, seen from its weapon list.

Behavior:

- Supplies the weapon rows that the frontend lists for a trial.

## Functions

None.

---

## Related

- Uses: [runtime_declarations](Include--Common--runtime_declarations), [sharedplayer](Include--Common--sharedplayer), [Include/Frontend/frontend](Include--Frontend--frontend), [types](Include--types)
- Used By: [navigation_actor_search_views](Include--Common--navigation_actor_search_views), [runtime_declarations](Include--Common--runtime_declarations), [archivedata](Include--Frontend--archivedata)
- Related Blobs: none
