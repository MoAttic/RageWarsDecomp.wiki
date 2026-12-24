<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Render--weapon_initializechargeandstartupcues_data) | [Up](Home) | [Next](Include--Scene--scene_updateanddrawworld)

# resmgr_string_memory

Source: `Include/Resmgr/resmgr_string_memory.h`

## Data

### struct MessageSemaphore

```c
struct MessageSemaphore
```

Single-message queue used by the acquire/release helpers.

Behavior:

- A caller takes and gives the semaphore through its one message queue.

## Functions

None.

---

## Related

- Uses: none
- Used By: [Source/Frontend/image](Source--Frontend--image), [node](Source--Frontend--node), [Source/Menu/Gfx/image](Source--Menu--Gfx--image), [printf](Source--Menu--Gfx--printf), [note](Source--Menu--Pak--note), [snapshot](Source--Menu--Pak--snapshot), [timer](Source--Menu--Pak--timer), [math_controller_events](Source--Ui--Smos--Controller--math_controller_events), [SM_SMngr](Source--Ui--Smos--SM_SMngr), [Source/Ui/Smos/stream](Source--Ui--Smos--stream), [pakinterfacescreen](Source--Ui--Tsmos--Screens--pakinterfacescreen), [smp_button](Source--Ui--Tsmos--Smp--smp_button), [smp_fade](Source--Ui--Tsmos--Smp--smp_fade), [smp_flicker](Source--Ui--Tsmos--Smp--smp_flicker), [smp_frameanim](Source--Ui--Tsmos--Smp--smp_frameanim), [smp_overlay](Source--Ui--Tsmos--Smp--smp_overlay), [smp_slider](Source--Ui--Tsmos--Smp--smp_slider), [x_math](Source--Ui--XFiles--x_math), [x_plus](Source--Ui--XFiles--x_plus), [x_stdio](Source--Ui--XFiles--x_stdio), [n64eng](Source--Ui--n64eng), [ai](Source--ai)
- Related Blobs: none
