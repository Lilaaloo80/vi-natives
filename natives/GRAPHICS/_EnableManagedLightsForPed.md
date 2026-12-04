---
ns: GRAPHICS
aliases: ["_ENABLE_MOVABLE_LIGHTS_FOR_PED"]
confidence: rage.tools r1-medium
---
## _ENABLE_MANAGED_LIGHTS_FOR_PED

```c
// 0xC69645F312B47851
void _ENABLE_MANAGED_LIGHTS_FOR_PED(Ped p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044FE6B0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Type-3 entity: appends a 0x90-byte entry to light manager 0x14A02D000 ped list +0x3C/+0x40; inverse of 0xE901 _DISABLE_MANAGED_LIGHTS_FOR_PED, same noun as _GET_MANAGED_LIGHT_*. Window ENABLE_AMBIENT_ROAD_POPULATION..SET_AIR_DRAG holds. Was MOVABLE."
}
```
