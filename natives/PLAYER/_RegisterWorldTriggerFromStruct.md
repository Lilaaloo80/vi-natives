---
ns: PLAYER
aliases: ["_REGISTER_TRACKED_DATA_RECORD"]
confidence: rage.tools estimate low
---
## _REGISTER_WORLD_TRIGGER_FROM_STRUCT

```c
// 0x0E602F844822A017
int _REGISTER_WORLD_TRIGGER_FROM_STRUCT(Any* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04505310",
 "calls": 22,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: from {entity|coords, duration f_20, type f_24, flags f_28/f_30, radius f_2C} makes a 0x130-byte record in sorted table 0x149e44d98 and returns its id; peers add entities (0x9280), toggle (0x8D54), target (0xDE06), release (0x4A92)."
}
```
