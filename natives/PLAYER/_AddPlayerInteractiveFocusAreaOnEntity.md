---
ns: PLAYER
aliases: ["_ADD_PLAYER_INTERACTIVE_FOCUS_ALT_PRESET_ON_ENTITY"]
confidence: rage.tools exe-ghidra-medium
---
## _ADD_PLAYER_INTERACTIVE_FOCUS_AREA_ON_ENTITY

```c
// 0x53B7109E57A7520A
void _ADD_PLAYER_INTERACTIVE_FOCUS_AREA_ON_ENTITY(int player, Entity p1, Hash preset, Any* area, Any* params, BOOL attach, Vector3 offset, Entity p7, int flags, float heading, Vector3 extra);
```

## Parameters
* **player**:
* **p1**:
* **preset**:
* **area**:
* **params**:
* **attach**:
* **offset**:
* **p7**:
* **flags**:
* **heading**:
* **extra**:

## Research
```json
{
 "rva": "0x044FDEF0",
 "calls": 12,
 "arg_cells": 15,
 "return_cells": 0,
 "evidence": "FUN_14451ab20: resolves the entity, requires shape type 0xC, attaches via SharedBy2 and adds through the same focus adder as _ADD_PLAYER_INTERACTIVE_FOCUS_PRESET; scripts pass e.g. an elevator car entity: entity form of 0xB7A6"
}
```
