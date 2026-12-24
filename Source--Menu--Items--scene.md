<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Source--Menu--Items--return) | [Up](Home) | [Next](Source--Menu--Items--session)

# scene

Source: `Source/Menu/Items/scene.c`

## Data

None.

## Functions

### Scene_CopySimpleModelHeader

```c
void Scene_CopySimpleModelHeader(void *level, void *buffer, s32 name);
```

Copies the header of a named model of a level into a buffer.

Behavior:

- Clears the model slot of the buffer when the level has no such model, and otherwise fills the header from the model resource.

Parameters:

- `level`: level that holds the model table.
- `buffer`: destination header.
- `name`: model id to find.

---

## Related

- Uses: [Source/Engine/scene](Source--Engine--scene), [Source/Engine/session](Source--Engine--session)
- Used By: none
- Related Blobs: none
