---
ns: PED
aliases: ["_IS_PED_STATUS_FLAG_SET"]
confidence: rage.tools estimate low
---
## _IS_PED_ALERTED

```c
// 0x1DBE99FD7A931702
BOOL _IS_PED_ALERTED(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E8C100",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: identical impl 143ea0360 to _IS_ALERTED (component 0x4c +0x18 bit 5), the PED-prefixed alias; tattoo hangout releases the partner when true. Sits _IS_PED_A_COP < x < _IS_PED_WEARING_ITEM_IN_CATEGORY."
}
```
