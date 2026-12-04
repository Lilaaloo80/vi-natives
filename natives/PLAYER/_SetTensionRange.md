---
ns: PLAYER
aliases: ["_SET_THREAT_RESPONSE_RANGE"]
confidence: rage.tools iter2-medium
---
## _SET_TENSION_RANGE

```c
// 0x30E8571B2AD85E6A
void _SET_TENSION_RANGE(Ped p0, float p1, float p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04508E00",
 "calls": 57,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "Writes both floats to +0x174/+0x178 of ped comp 0x40, beside +0x17c/+0x180 that _SET_TENSION_OVERRIDE writes; scripts pass (ped,-1,-1)/(ped,-1,0) with relationship and event-blocking setup. Sorts between its _SET_TENSION_OVERRIDE twin and _SET_THREAT_*."
}
```
