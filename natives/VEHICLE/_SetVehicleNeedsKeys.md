---
ns: VEHICLE
confidence: rage.tools estimate low
---
## _SET_VEHICLE_NEEDS_KEYS

```c
// 0xE0EF4FFB6A7C23C7
void _SET_VEHICLE_NEEDS_KEYS(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A93EA0",
 "calls": 65,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: vehicle comp 0x12 (owner/fuel/nitrous comp) flags +0x10 bit 13, notify 0xd; _GET_VEHICLE_PED_WOULD_STEAL masks bit 13 (0x2000); set 1 with DOORS_LOCKED/alarm/_SET_ENTITY_OWNER. 'keys' noun guessed. Window MODEL_IS_SUPPRESSED..NO_EXPLOSION."
}
```
