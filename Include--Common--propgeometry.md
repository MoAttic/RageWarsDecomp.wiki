<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--probe) | [Up](Home) | [Next](Include--Common--rec)

# propgeometry

Source: `Include/Common/propgeometry.h`

## Data

### struct PackedPlacedPropDefinition

```c
struct PackedPlacedPropDefinition
```

No docblock yet.

Behavior:

- Stores the packed on-disk definition of a placed prop with its scale, ids, model, extents and grid cell.

### struct PlacedPropRecord

```c
struct PlacedPropRecord
```

No docblock yet.

Behavior:

- Holds one unpacked placed prop with its position, scale, extents, ids, model, flags and rotation bytes.

### struct PropGeometry

```c
struct PropGeometry
```

No docblock yet.

Behavior:

- Describes the collision geometry of a prop with its kind, radius, variant, material, speed and squared radius.

### struct StaticModelAnimationDescriptor

```c
struct StaticModelAnimationDescriptor
```

No docblock yet.

Behavior:

- Describes the animation of a static model with its kind, gate, keys, argument, scene visibility flags and period.

### struct ResourceOwner

```c
struct ResourceOwner
```

No docblock yet.

Behavior:

- Overlays a resource owner to expose its key, index, selected entry, size and resource pointer.

## Functions

None.

---

## Related

- Uses: [manager](Include--Common--manager), [probe](Include--Common--probe), [resident_event_handler](Include--Common--resident_event_handler), [runtime_declarations](Include--Common--runtime_declarations), [sharedplayer](Include--Common--sharedplayer), [types](Include--types)
- Used By: [Include/Engine/Instance/Statinst/statinst](Include--Engine--Instance--Statinst--statinst), [simpinst](Source--Engine--Instance--simpinst), [Source/Engine/Instance/statinst](Source--Engine--Instance--statinst), [linked](Source--Ui--Tsmos--Smp--linked)
- Related Blobs: none
