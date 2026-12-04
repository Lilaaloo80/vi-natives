---
ns: PED
confidence: rage.tools exe-ghidra-medium
---
## _GET_PED_MAX_BASE_HEALTH

```c
// 0xD02624B2F79FC723
int _GET_PED_MAX_BASE_HEALTH(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BCD240",
 "calls": 23,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "(int) of float +0x34 in the damage component record beside max health +0x38 (GET_PED_MAX_HEALTH is next); scripts SET_ENTITY_HEALTH(ped, X*0.22) and compare GET_ENTITY_HEALTH with X*0.45/0.25."
}
```
