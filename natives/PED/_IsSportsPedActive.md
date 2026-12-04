---
ns: PED
aliases: ["_IS_PED_WEAPON_ARMED", "_IS_PED_WORKING_AMBIENT_ROUTINE"]
confidence: rage.tools estimate low
---
## _IS_SPORTS_PED_ACTIVE

```c
// 0x9F0E5AAAC37EC2B4
BOOL _IS_SPORTS_PED_ACTIVE(Ped p0, BOOL p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x044C0AF0",
 "calls": 4,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "LOW: ped comp shared with _SET_SPORTS_PED_*/_CLEAR_SPORTS_PED_STATE: +0x10 bit 0, p1 also needs bit 15, p2 needs +0x370 bit 2 clear. Only caller is the sports program that drives _SET_SPORTS_PED_ENABLED; noun from that subsystem."
}
```
