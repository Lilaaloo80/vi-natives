---
ns: PED
aliases: ["_IS_PED_EJECTING"]
confidence: rage.tools iter2-medium
---
## _IS_PED_EFFECT_ACTIVE

```c
// 0x4A3A181499F79EF6
BOOL _IS_PED_EFFECT_ACTIVE(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BD0260",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Ped comp 0x49 float array +0x240, sized by the model's entry in the table _START_PED_WETNESS_EFFECT uses; true when any value > 0. stuntpromoterplane calls _START_PED_WETNESS_EFFECT only when it is false. Sorts _IS_PED_DYING < x < _IS_PED_EFFECTIVELY_DRUNK."
}
```
