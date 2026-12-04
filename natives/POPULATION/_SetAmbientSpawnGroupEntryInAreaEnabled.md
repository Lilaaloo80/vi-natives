---
ns: POPULATION
aliases: ["_SET_AMBIENT_SPAWN_GROUP_ITEMS_IN_AREA_ENABLED"]
confidence: rage.tools exe-ghidra-medium
---
## _SET_AMBIENT_SPAWN_GROUP_ENTRY_IN_AREA_ENABLED

```c
// 0x9BC489587F2FAA6A
void _SET_AMBIENT_SPAWN_GROUP_ENTRY_IN_AREA_ENABLED(Vector3 coords, float radius, BOOL toggle);
```

## Parameters
* **coords**:
* **radius**:
* **toggle**:

## Research
```json
{
 "rva": "0x045061B0",
 "calls": 245,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "(coords, radius, bool): FUN_1417e26e0 visits spawn group entries near the point and sets +0x5D on each whose shape contains it (area form of 0x9A55); radii 5-15 in scripts"
}
```
