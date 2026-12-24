<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Common--brain) | [Up](Home) | [Next](Include--Common--callback)

# breakable_hits

Source: `Include/Common/breakable_hits.h`

## Data

### struct BreakableHitContext

```c
struct BreakableHitContext
```

The level actor as hit handling reads it, with its team ids and hit counters.

Behavior:

- Hit handling MUST destroy the actor once a hit limit is passed.

### struct BreakableDefinition

```c
struct BreakableDefinition
```

An actor definition as breakable setup reads it.

Behavior:

- Setup MUST take flags, trigger value and health from it.

## Functions

None.

---

## Related

- Uses: [sharedplayer](Include--Common--sharedplayer), [vector4f](Include--Common--vector4f), [types](Include--types)
- Used By: [actionai](Source--Ai--Devices--actionai), [damageai](Source--Ai--Devices--damageai), [devicecallback](Source--Ai--Devices--devicecallback), [spawnai](Source--Ai--Devices--spawnai), [turretai](Source--Ai--Enemies--turretai)
- Related Blobs: none
