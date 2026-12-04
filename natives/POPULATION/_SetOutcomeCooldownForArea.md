---
ns: POPULATION
aliases: ["_SET_OFF_LIMITS_AREA_LEVEL"]
confidence: rage.tools estimate low
---
## _SET_OUTCOME_COOLDOWN_FOR_AREA

```c
// 0xC38B72A5450365B5
void _SET_OUTCOME_COOLDOWN_FOR_AREA(int p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04506DE0",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: script area ext 0x71 -> per-outcome duration table -> area id stored in timed map 0x149e256f8 until now+duration; scripts pass outcome 14 as for _RECORD_INSTANCE_OUTCOME_BY_GUID. Sorts _SET_MODIFIER_PRESET_FOR_SCRIPT < x."
}
```
