---
ns: LAW
confidence: rage.tools estimate low
---
## _IS_THREATENED

```c
// 0x6B0928717A6B6325
BOOL _IS_THREATENED(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BD2390",
 "calls": 22,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: returns byte +0x245 of the same law component (slot 0x10) whose +0x244 _IS_SUSPECT_VISIBLE reads; story000 ORs it with _SHOULD_PED_DEFER_INTERACTION(ped,1) for player and partner on foot as a blocker. Noun is a guess."
}
```
