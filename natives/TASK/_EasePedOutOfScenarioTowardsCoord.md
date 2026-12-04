---
ns: TASK
aliases: ["_EXIT_PED_SCENARIO_TOWARDS_COORD", "_END_PED_SCENARIO_TOWARDS_COORD"]
confidence: rage.tools estimate low
---
## _EASE_PED_OUT_OF_SCENARIO_TOWARDS_COORD

```c
// 0x6F9534D741E19A55
void _EASE_PED_OUT_OF_SCENARIO_TOWARDS_COORD(Ped p0, BOOL immediately, Vector3 coords);
```

## Parameters
* **p0**:
* **immediately**:
* **coords**:

## Research
```json
{
 "rva": "0x044BDE00",
 "calls": 183,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "LOW: ped in scenario state (+0xe8&0x380000==0x180000) gets an exit request, optional coords (FLT_MAX none), type 0x1c/0x27; also used in sequences. Renamed for order: 0x044BDE00 must sort before _EMIT_FISHING_EVENT; End.. sorts after it."
}
```
