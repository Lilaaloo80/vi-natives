---
ns: TASK
confidence: rage.tools estimate low
---
## _GET_HANDLE_FROM_SCENARIO_ENTITY_ID

```c
// 0x73F8039A431D57CB
Entity _GET_HANDLE_FROM_SCENARIO_ENTITY_ID(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A832A0",
 "calls": 4,
 "arg_cells": 1,
 "return_cells": 2,
 "evidence": "LOW: looks the id up in map 0x14a4a14a8, record +4 is a pool index (144f8cb60) turned into a script handle; scripts pass _GET_ATTACHED_ENTITY_ID_OF_SCENARIO_POINT. Sorted run GetFishingTackleEntity<X<GetHasPedGotWeapon."
}
```
