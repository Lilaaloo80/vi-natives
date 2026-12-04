---
ns: PED
aliases: ["_GET_PED_PAIRED_ENTITY"]
confidence: rage.tools iter2-medium
---
## _GET_PED_OWNING_AI_GROUP

```c
// 0x9272C400555EBD7D
Entity _GET_PED_OWNING_AI_GROUP(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BF4750",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 2,
 "evidence": "Same pool scan as _IS_PED_PART_OF_AI_GROUP (live group whose member list holds the ped) but returns that group's handle +0x1C8; scripts pass it to _ADD_ITEM_TO_AI_GROUP_SECTION; GetAiGroupOfPed would fail the GetNum..GetPlayer window"
}
```
