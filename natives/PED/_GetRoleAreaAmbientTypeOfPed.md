---
ns: PED
aliases: ["_GET_RESPONSE_GROUP_OF_PED"]
confidence: rage.tools iter2-medium
---
## _GET_ROLE_AREA_AMBIENT_TYPE_OF_PED

```c
// 0x21C0E8FEBFE08354
Hash _GET_ROLE_AREA_AMBIENT_TYPE_OF_PED(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BCE500",
 "calls": 28,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Ped role component (_SET_PED_ROLE, _GET_PED_SEARCH_STATE) +0x128 script area (144f1f810) -> extension 0x78 +8, the hash _SET_SCRIPT_AREA_AMBIENT_TYPE writes; raid script sets it then compares peds to it. GET_RELATIONSHIP_BETWEEN_PEDS<x<GET_SAFE_COORD."
}
```
