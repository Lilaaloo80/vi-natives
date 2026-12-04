---
ns: PLAYER
aliases: ["_SET_PLAYER_WATCH_TARGET"]
confidence: rage.tools estimate low
---
## _SET_PLAYER_WORLD_TRIGGER_TARGET

```c
// 0xDE0658B8A0336CC0
void _SET_PLAYER_WORLD_TRIGGER_TARGET(int p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04508680",
 "calls": 9,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: builds a target from {type,entity,coords} (1 entity, 2/3 coords) and stores it via FUN_14282d910 in the 0x149e44d98 record of the id (as _REGISTER_WORLD_TRIGGER_FROM_STRUCT); scripts pass a tagged ped. Window SetPlayerVehicleDefense..<x<SetSpecial."
}
```
