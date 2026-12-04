---
ns: PED
aliases: ["CREATE_PED", "_CREATE_PED"]
confidence: rage.tools iter1-medium
---
## _CREATE_PED_WITH_FLAGS

```c
// 0x0565F19B487129C6
Any _CREATE_PED_WITH_FLAGS(Hash model, Vector3 coords, float heading, BOOL isNetwork, BOOL bScriptHostPed, BOOL p5, Any models, BOOL p7, float rotation, Any cancelToken, int typeHandle);
```

## Parameters
* **model**:
* **coords**:
* **heading**:
* **isNetwork**:
* **bScriptHostPed**:
* **p5**:
* **models**:
* **p7**:
* **rotation**:
* **cancelToken**:
* **typeHandle**:

## Return value

## Research
```json
{
 "rva": "0x04BC9040",
 "calls": 1,
 "arg_cells": 12,
 "return_cells": 1,
 "evidence": "0x04BC9040->14115ab20->FUN_14115af50(arg4=1)->FUN_14115b2f0 is the sole model-hash ped creator (async Task<Handle> like official CREATE_OBJECT/GIVE_LOADOUT_TO_PED), also called by _CREATE_PED_POPULATION_SET; sorts last of CreatePed* run, proving bare official CREATE_PED. [skeptic: 12 cells vs 8/9 (array, extra vector, "
}
```
