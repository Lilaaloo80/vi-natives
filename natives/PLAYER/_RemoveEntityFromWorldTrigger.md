---
ns: PLAYER
aliases: ["_REMOVE_ENTITY_FROM_DATA_RECORD", "_REMOVE_ENTITY_FROM_INTERACTION_ENTRY"]
confidence: rage.tools r1-medium
---
## _REMOVE_ENTITY_FROM_WORLD_TRIGGER

```c
// 0xEA6D46237CA963C7
BOOL _REMOVE_ENTITY_FROM_WORLD_TRIGGER(Entity p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04505600",
 "calls": 32,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Locks 0x1478AFB28, binary-searches the 0x149E44D98 records that _REGISTER_WORLD_TRIGGER_FROM_STRUCT creates, removes the entity, returns BOOL. INTERACTION_GROUP is another table's noun; 0x9280 adder renamed alike. Fits RemoveAmbientPeds<x<RemovePlayer."
}
```
