<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Fx--us_screen_message_data) | [Up](Home) | [Next](Include--Game--player_rules)

# attack_selectweightedattackbehavior

Source: `Include/Game/attack_selectweightedattackbehavior.h`

## Data

### struct WeightSource

```c
struct WeightSource
```

The character intelligence read to choose an attack.

Behavior:

- Attack selection weighs the close, medium and far attack comfort of the character.

## Functions

None.

---

## Related

- Uses: [box_contact](Include--Common--box_contact), [resident_event_handler](Include--Common--resident_event_handler), [runtime_declarations](Include--Common--runtime_declarations), [sharedplayer](Include--Common--sharedplayer), [types](Include--types), [player_updateplayercamera](Source--Ai--player_updateplayercamera)
- Used By: [attack](Source--Ai--Nav--attack), [reselect](Source--Ai--Nav--reselect)
- Related Blobs: none
