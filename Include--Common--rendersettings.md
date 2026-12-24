<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--rendercounters) | [Up](Home) | [Next](Include--Common--rendersortrecord)

# rendersettings

Source: `Include/Common/rendersettings.h`

## Data

### struct RenderSettings

```c
struct RenderSettings
```

Render settings of the session at offset 0x26D8C.

Behavior:

- The light direction MUST be normalized before the ready flag is set. The leading words have no known reader.

## Functions

None.

---

## Related

- Uses: [sharedplayer](Include--Common--sharedplayer), [types](Include--types)
- Used By: [game_session](Include--Common--game_session), [Source/Engine/session](Source--Engine--session)
- Related Blobs: none
