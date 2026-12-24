<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Data--rest_source_records) | [Up](Home) | [Next](Include--Data--sn_link_records)

# rom_callback_word

Source: `Include/Data/rom_callback_word.h`

## Data

### struct RomCallbackWord

```c
struct RomCallbackWord
```

Stored 32-bit callback/state word, including null (zero). Callback words are virtual addresses, called unchanged: Vhandler_MapBootstrapAddressRange maps 0x00200000 through the TLB. They are not handler indices or offsets to which a caller adds 0x80000000. Data links retain their full address.

Behavior:

- A stored callback or state word is called by its full virtual address, and zero means no callback.

## Functions

None.

---

## Related

- Uses: [types](Include--types)
- Used By: [ai_behaviour_types](Include--Common--ai_behaviour_types), [runtime_declarations](Include--Common--runtime_declarations), [rest_source_records](Include--Data--rest_source_records)
- Related Blobs: none
