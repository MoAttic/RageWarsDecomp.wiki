<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Source--Menu--join) | [Up](Home) | [Next](Source--Menu--option)

# level

Source: `Source/Menu/level.c`

## Data

None.

## Functions

### Level_ToggleGameFlagOne

```c
s32 Level_ToggleGameFlagOne(void);
```

Menu callback that flips the first game option flag.

Behavior:

- XORs bit 0 of g_gameSettingsOptionFlags.

Returns: 0.

---

## Related

- Uses: [Include/Common/level](Include--Common--level), [world](Include--Common--world)
- Used By: none
- Related Blobs: none
