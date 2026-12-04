---
ns: VEHICLE
aliases: ["_SET_ORBIT_TASK_HEIGHT"]
confidence: rage.tools estimate low
---
## _SET_OVERRIDE_HELI_TARGET_HEIGHT

```c
// 0x6670D09317835129
void _SET_OVERRIDE_HELI_TARGET_HEIGHT(Vehicle p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044C37F0",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: heli only (+0xFA==5): vehicle task 0x214 +0x474 = float; billionairepenthouse passes the target entity's z just before 0x54D9 aims the heli at it. Task 0x214 unidentified, noun a guess. Sorts _SET_OBJECTIVE_BLIP_ACTIVE < x < _SET_PAUSEMAP_*."
}
```
