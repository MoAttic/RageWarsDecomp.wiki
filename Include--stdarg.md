<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--pickup_layouts) | [Up](Home) | [Next](Include--types)

# stdarg

Source: `Include/stdarg.h`

## Data

None.

## Functions

### StdargTake

```c
static STDARG_INLINE char *StdargTake(va_list *ap, unsigned int size, unsigned int alignment);
```

Takes the next variadic argument slot: aligns the cursor, advances it past the argument rounded to 4 bytes and returns the slot.

Parameters:

- `ap`: Argument cursor to advance.
- `size`: Size of the argument in bytes.
- `alignment`: Alignment of the argument in bytes.

Returns: Pointer to the argument slot.

### StdargTake

```c
static char *StdargTake(va_list *ap, unsigned int size, unsigned int alignment, int floating);
```

Takes the next variadic argument slot of the native compiler layout, including the saved floating point cursor cases, and advances the cursor.

Parameters:

- `ap`: Argument cursor to advance.
- `size`: Size of the argument in bytes.
- `alignment`: Alignment of the argument in bytes.
- `floating`: Nonzero when the argument is floating point.

Returns: Pointer to the argument slot.

---

## Related

- Uses: [runtime_declarations](Include--Common--runtime_declarations)
- Used By: [debug](Source--Menu--Gfx--debug), [x_stdio](Source--Ui--XFiles--x_stdio)
- Related Blobs: none
