<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--pak_save_text) | [Up](Home) | [Next](Include--Common--particle_lighting)

# pakqueuestate

Source: `Include/Common/pakqueuestate.h`

## Data

### struct PakQueueState

```c
struct PakQueueState
```

Status byte and message queue of controller pak operations.

Behavior:

- Control code locks the pak through the queue.

## Functions

None.

---

## Related

- Uses: [runtime_declarations](Include--Common--runtime_declarations), [types](Include--types)
- Used By: [Source/Ai/player](Source--Ai--player), [playerai](Source--Ai--playerai), [control](Source--Engine--control), [Source/Engine/session](Source--Engine--session), [tengine](Source--Engine--tengine), [playercount](Source--Frontend--playercount), [Source/Menu/Items/game](Source--Menu--Items--game), [playerstate](Source--Menu--Misc--playerstate), [note](Source--Menu--Pak--note), [prompt](Source--Menu--Pak--prompt), [timer](Source--Menu--Pak--timer), [extraoptions](Source--Menu--extraoptions), [initial](Source--Multi--initial), [confirming](Source--Ovlgame--confirming), [Source/Ovlgame/player](Source--Ovlgame--player), [smp_overlay](Source--Ui--Tsmos--Smp--smp_overlay), [ovlgame](Source--ovlgame)
- Related Blobs: none
