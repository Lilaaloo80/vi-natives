---
ns: PED
aliases: ["_ARE_PEDS_IN_SAME_GROUP", "_ARE_BOTH_PEDS_IN_SAME_SQUAD"]
confidence: rage.tools r1-medium
---
## _ARE_BOTH_PEDS_IN_SAME_BUDDY_GROUP

```c
// 0xAB7822DC01A10F2D
BOOL _ARE_BOTH_PEDS_IN_SAME_BUDDY_GROUP(Ped p0, Ped p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04BC6B20",
 "calls": 22,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "ped1 comp (slot 0xe) +0x680 group handle, membership test of ped2 in it; same comp/field _HAS_BUDDY_GROUP reads, beside _SET_ENABLE_BUDDY_MODE +0x688. Noun COMPANION -> BUDDY to match the family. Fits ARE_ALL_RESERVED_AMBIENT_PEDS_READY<x<ARE_PED_AWARE."
}
```
