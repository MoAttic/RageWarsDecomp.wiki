<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Source--Menu--Gfx--printf) | [Up](Home) | [Next](Source--Menu--Items--batch)

# video

Source: `Source/Menu/Gfx/video.c`

## Data

None.

## Functions

### Gfx_BlinkVideoUnlessBypassed

```c
void Gfx_BlinkVideoUnlessBypassed(s32 bypass);
```

Blinks the video output forever, as a fatal error signal, unless bypassed.

Behavior:

- Returns at once for a bypass of 5. For any other value it never returns and toggles the video blanking in a steady rhythm.

Parameters:

- `bypass`: value 5 skips the blink and returns.

---

## Related

- Uses: [texture](Include--Common--texture)
- Used By: none
- Related Blobs: none
