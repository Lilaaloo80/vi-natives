---
ns: POPULATION
aliases: ["_SET_ALLOWED_EVENT_RESPONSE_PARAMS", "_SET_AMBIENT_POPULATION_OVERRIDE"]
confidence: rage.tools estimate low
---
## _SET_AMBIENT_PED_FILTER

```c
// 0xFF04DAC2F12D72B5
void _SET_AMBIENT_PED_FILTER(int p0, int p1, int p2, Hash p3, Hash p4, Hash p5);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:
* **p5**:

## Research
```json
{
 "rva": "0x04505FB0",
 "calls": 4,
 "arg_cells": 6,
 "return_cells": 0,
 "evidence": "LOW: (29-bit include/exclude ped flags, volume, two population sets, value) shaped like RDR3 _ADD_AMBIENT_AVOIDANCE_RESTRICTION but into one global struct 0x1492db2c0; prison scripts pass (0,0,0,0,0,faction) with _SET_ALL_POLICE_IGNORE_PED(player,1)."
}
```
