---
ns: SCRIPT
confidence: rage.tools iter2-medium
---
## _IS_SCRIPT_INSTANCE_UNAVAILABLE

```c
// 0xBF689561B112C108
int _IS_SCRIPT_INSTANCE_UNAVAILABLE(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A89660",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Instance pool 14a922ec8 handle (index<<8|gen): returns 5 when stale, else a status code from the GUID-map walk; 0 means usable. story000 skips entries on non-zero. Pool shared with _RECORD_SCRIPT_INSTANCE_OUTCOME. Window IsRoute..IsSeatWarpOnly."
}
```
