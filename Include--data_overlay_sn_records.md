<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--data_overlay_layouts) | [Up](Home) | [Next](Include--frontend_symbols)

# data_overlay_sn_records

Source: `Include/data_overlay_sn_records.h`

## Data

### struct SnLe16

```c
struct SnLe16
```

SN Systems files store integer fields in little endian order. Keeping the encoded fields byte-aligned also preserves the variable-length record ABI.

Behavior:

- A 16 bit value is stored as two bytes in little endian order, so the record keeps the byte layout of the SN Systems files.

### struct SnLe32

```c
struct SnLe32
```

A 32 bit value stored as four little endian bytes.

Behavior:

- A 32 bit value of an SN Systems file is stored as four bytes in little endian order.

## Functions

None.

---

## Related

- Uses: [types](Include--types)
- Used By: [sn_link_records](Include--Data--sn_link_records), [pakinterfacescreen](Source--Ui--Tsmos--Screens--pakinterfacescreen)
- Related Blobs: none
