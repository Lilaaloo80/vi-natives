---
ns: PED
confidence: rage.tools estimate low
---
## _DOES_TRACKED_TARGET_MATCH_ENTITY

```c
// 0xE69C8C59E50E965F
BOOL _DOES_TRACKED_TARGET_MATCH_ENTITY(Ped p0, Entity p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04BC9910",
 "calls": 2,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "LOW: (ped,entity)->BOOL: ped targeting comp, finds entity's entry with the CAN_PED_SEE_PED_CACHED lookup, true when entry byte +0x204==1; used beside CAN_PED_SEE_PED_CACHED. Window forces DoesThread..DoesVariation"
}
```
