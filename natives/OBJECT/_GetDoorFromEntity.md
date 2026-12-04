---
ns: OBJECT
confidence: rage.tools exe-behaviour
---
## _GET_DOOR_FROM_ENTITY

```c
// 0x00D31BCE46639701
Any _GET_DOOR_FROM_ENTITY(Object entity);
```

Returns the 64-bit door id of a door entity, the same id that _GET_DOOR_FROM_HASH returns for the hash the door was registered under; returns 0 for a null or unresolvable entity.

### Behaviour (from the code, not run in game)

The handler takes the native lock and passes the entity (two cells) to an internal function. That function returns 0 when the entity is null or cannot be resolved to a game object. Otherwise it derives the door key of the object, then looks up the door's record in the door registry; if bit 2 of the record's byte at offset 0x22 is clear, it also registers the door (function 0x1417CA630) before returning the id. So the call can change the registry, it is not a pure lookup.

### Usage in scripts

Scripts compare the result with the id from `_GET_DOOR_FROM_HASH` to tell whether an entity is a given door, for example `_GET_DOOR_FROM_ENTITY(entity) != _GET_DOOR_FROM_HASH(0xB72F8D87)` in a door event handler, or pass it to a door helper from a script timer.

### Why it was not run

The only way found to obtain a door entity is `_GET_OBJECT_FROM_DOOR_HASH`, which faulted in an earlier run and must not be called again. Calling this native on any other entity would go through the same door registry lock (0x14135EE10 region) in which that earlier fault happened, so no test was attempted. The return value for a non-door entity is unknown.

## Parameters
* **entity**: The door object entity to identify.

## Return value
The 64-bit door id of the entity, or 0 when the entity is null or cannot be resolved.

## Research
```json
{
 "rva": "0x03CD1AA0",
 "calls": 68,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "(object) -> door id 64-bit: FUN_143ce29f0 resolves the entity (FUN_14133bbd0, CObject per scripthook-vi), gets its door key (FUN_1452cac70, FUN_145335670), and registers the door through FUN_1417ca630 when record flag +0x22 bit 2 is clear before returning the id; the inverse of _GET_OBJECT_FROM_DOOR_HASH; ENTITY not OBJECT because the name must sort before the next handler _GET_DOOR_FROM_HASH"
}
```
