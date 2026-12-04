---
ns: PED
aliases: ["_DOES_PED_HAVE_ACTIVE_MOTION_FLAGS"]
confidence: rage.tools estimate low
---
## _DOES_PED_HAVE_COMBAT_STANCE

```c
// 0xE986E78B94B9F40F
BOOL _DOES_PED_HAVE_COMBAT_STANCE(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BF37D0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: ped comp +0x1EB0->+0x20 tests motion flag (set 2, bit 1). Script saves it with combat attributes 28/61 and restores via 0xD7E6 (_ENABLE_PED_COMBAT_STANCE); sits between _CLEAR_ and _ENABLE_PED_COMBAT_STANCE. Noun follows siblings."
}
```
