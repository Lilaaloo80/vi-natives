---
ns: VEHICLE
confidence: rage.tools exe-ghidra-medium
---
## _IS_FILL_VEHICLE_POPULATION_FINISHED

```c
// 0x3E044C412BDF60C5
BOOL _IS_FILL_VEHICLE_POPULATION_FINISHED();
```

## Return value

## Research
```json
{
 "rva": "0x04A88DC0",
 "calls": 4,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "() state DAT_14a922e74 == 0 (2/3 while a fill runs, 60 s limit); story000 waits on it beside IS_INSTANTLY_FILL_PED_POPULATION_FINISHED"
}
```
