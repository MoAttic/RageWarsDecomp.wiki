<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Data--CharacterPreview--character_preview) | [Up](Home) | [Next](Include--Data--Ui--event_handler_record)

# decode

Source: `Include/Data/Decode/decode.h`

## Data

### struct Huffman5ZeroRuns

```c
struct Huffman5ZeroRuns
```

Huffman table of five bit zero runs.

Behavior:

- The decoder reads its description and 546 table words from this record.

### struct Huffman9ZeroRuns

```c
struct Huffman9ZeroRuns
```

Huffman table of nine bit zero runs.

Behavior:

- The decoder reads its description and 986 table words from this record.

### struct HuffmanSingleZeroRuns

```c
struct HuffmanSingleZeroRuns
```

Huffman table of single zero runs.

Behavior:

- The decoder reads its description and 106 table words from this record.

## Functions

None.

---

## Related

- Uses: [rest_source_records](Include--Data--rest_source_records), [types](Include--types)
- Used By: [decoder](Source--Engine--Audio--decoder)
- Related Blobs: none
