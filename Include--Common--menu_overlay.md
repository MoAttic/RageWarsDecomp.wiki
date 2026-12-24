<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--menu_options_and_results) | [Up](Home) | [Next](Include--Common--menu_screen_elements)

# menu_overlay

Source: `Include/Common/menu_overlay.h`

## Data

### struct RecordSmpButtonEnsureButtonWrapper

```c
struct RecordSmpButtonEnsureButtonWrapper
```

No docblock yet.

Behavior:

- Record of a button widget being ensured, holding its resource, kind, width and surrounding word fields.

### struct NodeMenuCreateOverlayNode

```c
struct NodeMenuCreateOverlayNode
```

No docblock yet.

Behavior:

- Overlay node created for a menu, holding its tag, kind, alpha, flags, owner view and a value.

### struct Child

```c
struct Child
```

No docblock yet.

Behavior:

- Child menu object exposing its flags at offset 0x12 and its target pointer at offset 0x34.

### struct NodeMenuShowSlotById

```c
struct NodeMenuShowSlotById
```

No docblock yet.

Behavior:

- Overlay slot node identified by a 16-bit id, looked up when a slot is shown by id.

### struct sm_dlmultiuser_t

```c
struct sm_dlmultiuser_t
```

No docblock yet.

Behavior:

- Multi user overlay context with a root pointer, user count, up to four shown slot nodes and their lock flags.

### struct RecordSmpButtonWrapButtonWidget

```c
struct RecordSmpButtonWrapButtonWidget
```

No docblock yet.

Behavior:

- Record of a button widget being wrapped, holding its resource, kind, width and surrounding word fields.

### struct Mixer

```c
struct Mixer
```

No docblock yet.

Behavior:

- Audio mixer menu object with four handler widgets and a muted flag for each of them.

## Functions

None.

---

## Related

- Uses: [aiprofile](Include--Common--aiprofile), [Include/Frontend/frontend](Include--Frontend--frontend), [smp_records](Include--Menu--smp_records), [types](Include--types)
- Used By: [selectionscreenstate](Include--Common--selectionscreenstate), [results_player_panels](Include--Frontend--results_player_panels), [Source/Menu/Event/widget](Source--Menu--Event--widget)
- Related Blobs: none
