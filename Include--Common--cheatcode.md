<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--characterselectionroot) | [Up](Home) | [Next](Include--Common--colorentry)

# cheatcode

Source: `Include/Common/cheatcode.h`

## Data

### struct CheatCode

```c
struct CheatCode
```

One cheat code with its label, flags and sound.

Behavior:

- An entered code MUST apply the flags and play the sound.

### struct MenuPointerEntry

```c
struct MenuPointerEntry
```

A cheat record seen from its label: the records are offset by one word.

Behavior:

- Label lookups MUST step by the record size.

### struct EncodedTextEntry

```c
struct EncodedTextEntry
```

State of the encoded text entry editor, followed by its text table.

Behavior:

- The editor MUST keep the count within the buffer.

## Functions

None.

---

## Related

- Uses: [types](Include--types)
- Used By: [navigation_actor_search_views](Include--Common--navigation_actor_search_views), [runtime_declarations](Include--Common--runtime_declarations)
- Related Blobs: none
