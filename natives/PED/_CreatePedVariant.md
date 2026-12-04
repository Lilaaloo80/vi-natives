---
ns: PED
aliases: ["_CREATE_PED_LOCAL"]
confidence: rage.tools iter1-medium
---
## _CREATE_PED_VARIANT

```c
// 0xCF902F3C2A90438D
Any _CREATE_PED_VARIANT(Hash p0, Vector3 p1, float p2, BOOL p3, BOOL p4, BOOL p5, Any p6, BOOL p7, float p8, Any p9, int p10);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:
* **p5**:
* **p6**:
* **p7**:
* **p8**:
* **p9**:
* **p10**:

## Return value

## Research
```json
{
 "rva": "0x04BC8F60",
 "calls": 1,
 "arg_cells": 12,
 "return_cells": 1,
 "evidence": "0x04BC8F60->144beda10->FUN_14115af50(arg4=0)->FUN_14115b2f0: identical 12/1 async sig to CREATE_PED (0X0565F19B487129C6) except flag 0 vs 1, called in the same native.func_02F692 wrapper. Sorts between _CREATE_PED_POPULATION_SET and CREATE_PED in CREATE_GROUP..DELETE_PED."
}
```
