<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Source--Menu--Gfx--image) | [Up](Home) | [Next](Source--Menu--Gfx--printf)

# init

Source: `Source/Menu/Gfx/init.c`

## Data

None.

## Functions

### Gfx_InitializeFrontendServices

```c
void Gfx_InitializeFrontendServices(void);
```

Starts the stream and math services used by the frontend.

Behavior:

- Calls XStdio_InitializeStreams, then XMath_InitializeMath.

### Gfx_ShutdownFrontendServices

```c
void Gfx_ShutdownFrontendServices(void);
```

Stops the math and stream services used by the frontend.

Behavior:

- Calls XMath_ShutdownMath, then XStdio_ShutdownStreams.

---

## Related

- Uses: [texture](Include--Common--texture)
- Used By: none
- Related Blobs: none
