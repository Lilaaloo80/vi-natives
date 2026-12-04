---
ns: LAW
aliases: ["_SET_PED_TIMED_LAW_EXEMPTION_CLEARED"]
confidence: rage.tools estimate low
---
## _REVOKE_PED_TIMED_LAW_EXEMPTION

```c
// 0xA3DD97FFE6B3D281
void _REVOKE_PED_TIMED_LAW_EXEMPTION(Ped p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C1B400",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: ped law component (140d01e10) list +0x55a0: removes the id (0 -> area under ped via 140b43950/1440b12e0) and stamps time; inverse of 0x2353. Order RESET_ENTITY_LAW_RECORDS<x<SET_PED_TIMED; noun guessed."
}
```
