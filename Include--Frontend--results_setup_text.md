<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Frontend--results_player_panels) | [Up](Home) | [Next](Include--Frontend--screen)

# results_setup_text

Source: `Include/Frontend/results_setup_text.h`

## Data

None.

## Functions

### resultsUnavailable

```c
static inline char *resultsUnavailable(struct Shared_Game *game);
```

Returns the unavailable text of the results screen for the language of the game settings.

Parameters:

- `game`: Game settings record whose language picks the text.

Returns: The unavailable text.

### resultsFirstHeading

```c
static inline char *resultsFirstHeading(void);
```

Returns the team heading text of the results screen.

Returns: The heading text.

### resultsSecondHeading

```c
static inline char *resultsSecondHeading(void);
```

Returns the mode heading text of the results screen.

Returns: The heading text.

### resultsThirdHeading

```c
static inline char *resultsThirdHeading(void);
```

Returns the trial mode heading text of the results screen.

Returns: The heading text.

### resultsFourthHeading

```c
static inline char *resultsFourthHeading(void);
```

Returns the challenge mode heading text of the results screen.

Returns: The heading text.

---

## Related

- Uses: [shared_gameslot](Include--Common--shared_gameslot)
- Used By: [Source/Achieve/results](Source--Achieve--results), [scenariosetupscreen](Source--Ui--Tsmos--Screens--scenariosetupscreen)
- Related Blobs: none
