---
ns: ENTITY
confidence: corroborated
---
## DELETE_ENTITY

```c
// 0x42E65B68B32C7387
void DELETE_ENTITY(Any* entity);
```

Deletes the entity whose 16-byte handle is stored at the given address, if the calling script owns it, and clears that stored handle.

### Behavior (read from the game's code, not observed on a real entity)

The argument is a pointer to the entity handle, not the handle itself: scripts write `DELETE_ENTITY(ref entity)`. The handler resolves the 16 bytes at that address to an entity and checks that the entity belongs to the script that is running; only then is it removed, with a different routine per entity kind (three kinds are handled). Afterwards the 16 bytes are zeroed, also when the handle did not resolve or the entity belongs to another script, so the variable holds the null entity once the call returns. For one of the kinds the handle is left untouched when the removal routine reports that it could not delete it.

In Lua pass a `NativeBuffer(16)` holding the handle as two 64-bit halves (`entity.lo` at offset 0, `entity.hi` at offset 8).

### Tested

Only the null handle was run: a zeroed buffer stays zeroed, the call returns nothing and does not fault. Deleting a real entity was not run: entities are created asynchronously by the game's scripts, and the only entities available to a test are shared with other users of the game.

### Uncertain

What the ownership check compares (the entity's owner script against the current script thread) and what happens when a test runs with no script thread of its own were not established.

## Parameters
* **entity**: Address of the 16-byte entity handle to delete (`ref entity` in game scripts). The handle is cleared once the call returns.

## Research
```json
{
 "rva": "0x03C06FF0",
 "calls": 51,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0x4CD38C78BD19A497 (DELETE_ENTITY)"
}
```
