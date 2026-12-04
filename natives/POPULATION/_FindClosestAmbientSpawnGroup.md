---
ns: POPULATION
aliases: ["_FIND_MAP_ENTITY_GROUP_IN_SPHERE"]
confidence: rage.tools exe-ghidra-medium
---
## _FIND_CLOSEST_AMBIENT_SPAWN_GROUP

```c
// 0x521CC3260FDCB250
int _FIND_CLOSEST_AMBIENT_SPAWN_GROUP(Vector3 coords, float radius, BOOL skipFlagged);
```

## Parameters
* **coords**:
* **radius**:
* **skipFlagged**:

## Return value

## Research
```json
{
 "rva": "0x044FE9B0",
 "calls": 19,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "FUN_141de9010 walks the group table DAT_14a951d08 (same table as the ambient spawn group entry natives), keeps the nearest group within radius (pos +0x80), returns its index +0xB8 or -1; scripts pass the index to toggles next to SET_ALL_VEHICLE_GENERATORS_ACTIVE_IN_VOLUME"
}
```
