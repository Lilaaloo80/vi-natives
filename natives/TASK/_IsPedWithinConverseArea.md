---
ns: TASK
aliases: ["_IS_PED_WATCHING_PED"]
confidence: rage.tools iter1-medium
---
## _IS_PED_WITHIN_CONVERSE_AREA

```c
// 0xB8E5B1CB4CD9C024
BOOL _IS_PED_WITHIN_CONVERSE_AREA(Ped p0, Ped p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x044C0A40",
 "calls": 1,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "0x044C0A40->0x05e533a0: resolves two Peds (NOT IS_SCENARIO_OCCUPIED); ped0 requires slot 0x33, checks ped1 task 0xDD (follow-and-converse) +0x43c!=-1 & +0x46e&1, else spatial query type 0x1c at ped0 pos; story000 fails code 13 when true."
}
```
