---
ns: PLAYER
aliases: ["_UNREGISTER_INTERACTION_ASSIST", "_UNLOAD_SCRIPT_HANDLE"]
confidence: rage.tools estimate low
---
## _UNLINK_WORLD_TRIGGER

```c
// 0x4A921D6297615511
void _UNLINK_WORLD_TRIGGER(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x0450A410",
 "calls": 49,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: under lock 0x1478afb28 finds the id in the 0x149e44d98 records of _REGISTER_WORLD_TRIGGER_FROM_STRUCT and zeroes +0x68; the library then clears its stored id and active flag. Sorts after _UNLINK_INTERACTIVE_FOCUS, before UnlockBlipLocation."
}
```
