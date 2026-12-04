---
ns: PED
confidence: rage.tools estimate low
---
## _SET_PARTNER_PED_TARGET

```c
// 0x4526E32722845699
BOOL _SET_PARTNER_PED_TARGET(Ped p0, Ped p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04BD77A0",
 "calls": 1,
 "arg_cells": 5,
 "return_cells": 1,
 "evidence": "LOW: both peds must be protagonists (jason/lucia); on ped1's partner-motion object (+0x1dc0, class 0x62C05182, see _SET_PED_KEEP_PARTNER_MOTION) stores ped2 index +0x74, bool +0x12d, time +0x78; returns true. Window _SET_PAD.. < name < SET_PED_ACCURACY"
}
```
