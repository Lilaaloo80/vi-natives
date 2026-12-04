---
ns: PED
aliases: ["_GET_BUDDIES_OF_PED"]
confidence: rage.tools iter2-medium
---
## _GET_CHARACTER_BUDDIES

```c
// 0xABF64623D443A26C
int _GET_CHARACTER_BUDDIES(Ped p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04BCA760",
 "calls": 78,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "buddy component (beside +0x688 buddy-mode bit) +0x680 group tag: lists every other type-3 ped with it into the array, returns count; scripts gate it on 0xB35B and re-group each. Window CARRIER_AS_MOUNT..CHARACTER_CARRYING"
}
```
