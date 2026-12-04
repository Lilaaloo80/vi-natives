---
ns: PED
aliases: ["_GET_PED_LAST_DROPPED_HAT", "GET_PED_LAST_DROPPED_HAT"]
confidence: rage.tools exe-ghidra-medium
---
## _GET_PED_KNOCKED_OFF_HAT

```c
// 0x625203BDE08EB185
Object _GET_PED_KNOCKED_OFF_HAT(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BCD0D0",
 "calls": 4,
 "arg_cells": 2,
 "return_cells": 2,
 "evidence": "Returns the object handle stored in ped component 0x20 (object pool); third-party dump calls it _GET_PED_LAST_DROPPED_HAT but that sorts after GET_PED_LASSO_HOGTIE_FLAG, so a K... name; scripts compare it with a picked-up prop. [RDR2 same native: _GET_PED_LAST_DROPPED_HAT] [RDR2 same native: _GET_PED_LAST_DROPPED_HAT] "
}
```
