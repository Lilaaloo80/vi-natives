---
ns: PED
aliases: ["_CLEAR_INVENTORY_FLAGS_FOR_PED", "_CLEAR_INTERACTION_STATE_FLAGS"]
confidence: rage.tools iter2-medium
---
## _CLEAR_FORCED_FACING

```c
// 0x1C20467F01ED5D89
void _CLEAR_FORCED_FACING(Ped p0, BOOL p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04A7FA80",
 "calls": 22,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "Ped comp 0x20043: b1 clears bit 2 of +0x10 that _SET_FORCED_FACING_COORDS sets, b2 clears bits 4/8, then resets target slots +0xCD0/+0xD30. Script calls (player,1,1) when its target goes null. Sorts _CLEAR_DRIVING_* < x < CLEAR_LAST_DRIVEN_VEHICLE."
}
```
