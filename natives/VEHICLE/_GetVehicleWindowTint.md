---
ns: VEHICLE
aliases: ["GET_VEHICLE_WINDOW_TINT"]
confidence: rage.tools iter1-medium
---
## _GET_VEHICLE_WINDOW_TINT

```c
// 0x7B4F18B61EF608EC
int _GET_VEHICLE_WINDOW_TINT(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A87500",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "0x04A87500->0x04aaa4c0: GTA V official (Vehicle)->int; checks vehicle mod comp (0x144e681d0) fitted-item filter 0x86/0xf67067ef, returning 1 if fitted else -1 (WINDOWTINT_NONE). Scripts test <1 and >0 (nodrunkpassengers). Clean window after WHEELS_CAN_BREAK. [skeptic: Returns only 1 (an undecoded mod-item filter fitted"
}
```
