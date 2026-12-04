---
ns: MISC
confidence: rage.tools iter2-medium
---
## _TRY_GET_LOCATION_NUM_SUBLOCATIONS

```c
// 0x5200D00C0C67AB21
int _TRY_GET_LOCATION_NUM_SUBLOCATIONS(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04509DD0",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Location entry by id (1456b3cf0 on *0x149e25720), returns the count at entry +0x44 (0 if absent); scripts size an array with it and fill it via 0xA879 (_TRY_GET_LOCATION_SUBLOCATION_AT_INDEX, same +0x44 bound). Returns int, not bool."
}
```
