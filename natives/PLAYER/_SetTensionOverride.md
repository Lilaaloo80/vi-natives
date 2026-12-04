---
ns: PLAYER
aliases: ["_SET_THREAT_RESPONSE_BLEND"]
confidence: rage.tools estimate low
---
## _SET_TENSION_OVERRIDE

```c
// 0x57B35A271FB52BD2
void _SET_TENSION_OVERRIDE(Ped p0, float p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04508DA0",
 "calls": 23,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "LOW: ped component 0x40 +0x17c = min(v,1) or -1 below -1, +0x180 = bool; same component +0x174/+0x178 is _SET_TENSION_RANGE. Scripts ramp 0..1 and reset -1 beside cop relationship changes."
}
```
