<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Engine--Instance--gobjinst_layouts) | [Up](Home) | [Next](Include--Engine--Instance--Statinst--statinst)

# insthdr_layouts

Source: `Include/Engine/Instance/insthdr_layouts.h`

## Data

### struct MeasureDefinition

```c
struct MeasureDefinition
```

Definition record of an actor that the size measures read.

Behavior:

- Holds the actor kind and three measure values at offsets 0x18, 0x2C and 0xF0.

### struct MeasureResource

```c
struct MeasureResource
```

Model resource that the size measures read.

Behavior:

- Holds the packed measure value at offset 0x14.

### struct MeasureModel

```c
struct MeasureModel
```

Model of an actor that the size measures read.

Behavior:

- Holds the model resource pointer at offset 0x30.

### struct MeasureOwner

```c
struct MeasureOwner
```

Owner of an actor that the size measures read.

Behavior:

- Holds the redirect actor that stands in for the owner at offset 0x80C.

### struct MeasureObject

```c
struct MeasureObject
```

Actor record that the size measures read.

Behavior:

- Holds the actor kind, its definition, its flag word, its model and its owner.

## Functions

None.

---

## Related

- Uses: [types](Include--types)
- Used By: [insthdr](Source--Engine--Instance--insthdr)
- Related Blobs: none
