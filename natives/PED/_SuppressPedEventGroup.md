---
ns: PED
confidence: rage.tools exe-ghidra-medium
---
## _SUPPRESS_PED_EVENT_GROUP

```c
// 0x485DD97F8E207DDE
void _SUPPRESS_PED_EVENT_GROUP(Ped p0, int groupMask);
```

## Parameters
* **p0**:
* **groupMask**:

## Research
```json
{
 "rva": "0x04BDC440",
 "calls": 227,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "FUN_142cfae10 walks the event type registry and sets bit[type] in the ped's suppressed-event mask +0x5ac (the one _SUPPRESS_PED_EVENT_TYPE writes) for every type whose category flags match the mask. Scripts pass 8, 512 among _SUPPRESS_PED_EVENT_TYPE calls."
}
```
