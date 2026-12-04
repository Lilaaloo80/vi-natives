---
ns: OBJECT
confidence: rage.tools exe-ghidra-medium
---
## _SET_OBJECT_OWNED_BY_PED

```c
// 0xADD7D9C0205EDC80
void _SET_OBJECT_OWNED_BY_PED(Object p0, Ped p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04C173D0",
 "calls": 24,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "Resolves object and ped, links their entity ids via 1418175e0 which reaches the ownership functions of _SET_ENTITY_OWNER and SET_VEHICLE_HAS_BEEN_OWNED_BY_PLAYER; callers pass PLAYER_PED_ID or a scenario ped for a prop"
}
```
