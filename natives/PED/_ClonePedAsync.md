---
ns: PED
aliases: ["CLONE_PED"]
confidence: rage.tools iter1-medium
---
## _CLONE_PED_ASYNC

```c
// 0x8028290CFD9E5C58
Any _CLONE_PED_ASYNC(Ped p0, BOOL p1, BOOL p2, Any p3, BOOL p4, Any cancelToken, int typeHandle);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:
* **cancelToken**:
* **typeHandle**:

## Return value

## Research
```json
{
 "rva": "0x04BC8A50",
 "calls": 6,
 "arg_cells": 8,
 "return_cells": 1,
 "evidence": "0x04BC8A50->144bedde0 calls ped clone core FUN_145c4f370(ped,1,isNetwork,bScriptHostPed,copyHeadBlendFlag,6) -> Task<Handle> (async Task adaptation matching official CREATE_OBJECT/CREATE_PED); untaken official GTA5/RDR3 name sorting after flag=0 variant 0XF6BF. [skeptic: 8 cells vs CLONE_PED's 5 (extra unread cell 4 + "
}
```
