---
ns: WEAPON
confidence: rage.tools iter1-high
---
## _REMOVE_WEAPON_FROM_PED_BY_GUID

```c
// 0x6E7EEB7AAE3C48EA
int _REMOVE_WEAPON_FROM_PED_BY_GUID(Ped p0, Any* p1, Hash p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04A8D3D0",
 "calls": 50,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "0x04A8D3D0(impl 0x4aa4f90) resolves Ped, unpacks 16B weapon GUID (0x1410ff7b0), fetches ped inventory (0x1404dd470) and submits removal transfer via 0x14114a4c0 w/ removeReason (Hash('default') 46x), returning request ID. Exact RDR3 community _ name match; clean window."
}
```
