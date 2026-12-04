---
ns: PED
confidence: rage.tools exe-ghidra-medium
---
## _UNBLOCK_PED_EVENT_TYPE

```c
// 0x14D76F7A8AFEFF04
void _UNBLOCK_PED_EVENT_TYPE(Ped p0, int eventType);
```

## Parameters
* **p0**:
* **eventType**:

## Research
```json
{
 "rva": "0x04BDC840",
 "calls": 1845,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "FUN_144bddad0 builds a 128-bit mask with bit eventType and FUN_14199e8b0 clears it from +0x5ac, the mask _SUPPRESS_PED_EVENT_TYPE sets; 1844 call sites mirror the suppress calls."
}
```
