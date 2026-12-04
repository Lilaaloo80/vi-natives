---
ns: PED
aliases: ["_GET_PED_GLOBAL_FLAG", "_GET_PED_GENERAL_FLAG_STATE"]
confidence: rage.tools iter2-medium
---
## _GET_PED_GAMEPLAY_RESPONSE_FLAG

```c
// 0xA037B6BDB9712179
BOOL _GET_PED_GAMEPLAY_RESPONSE_FLAG(Ped p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04BCC6A0",
 "calls": 16,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Getter twin of _SET_PED_GAMEPLAY_RESPONSE_FLAG: tests the bit in masks +0x2f8/+0x2fc of comp 0x20, else a static default table; scripts test flags 4/16/17 then call the setter. Sorts _GET_PED_FLAG < x < _GET_PED_GRAPPLE_ACTION."
}
```
