---
ns: VEHICLE
confidence: rage.tools iter2-medium
---
## _SET_VEHICLE_DAMAGE_ENABLED

```c
// 0x09BC1070B32D8BD9
void _SET_VEHICLE_DAMAGE_ENABLED(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A926F0",
 "calls": 30,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Vehicle comp settings +0x278 byte = toggle, applied through the SET_VEHICLE_DAMAGE_SCALES setter; scripts pass !invincible after SET_ENTITY_INVINCIBLE and 0 with SET_VEHICLE_UNDRIVEABLE. Sorts CrimeResponseDisabled < x < DamageScales."
}
```
