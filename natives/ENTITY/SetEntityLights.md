---
ns: ENTITY
aliases: ["_SET_ENTITY_LIGHTS_ENABLED", "_SET_ENTITY_LIGHTS"]
confidence: rage.tools iter1-official
---
## SET_ENTITY_LIGHTS

```c
// 0xE2F865451423ED79
void SET_ENTITY_LIGHTS(Entity p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C14580",
 "calls": 207,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x03C14580->145efb3b0 sets bit 7 of entity+0xb0 from BOOL (3/0); 207 calls toggle vehicle lights beside SET_VEHICLE_ENGINE_ON; exact GTA V/Gen9 official ENTITY::SET_ENTITY_LIGHTS in window SET_ENTITY_IS_TARGET_PRIORITY..SET_ENTITY_LOAD_COLLISION_FLAG. [RDR2 same native: _SET_ENTITY_LIGHTS_ENABLED] [RDR2 same native: _S"
}
```
