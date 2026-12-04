---
ns: PED
aliases: ["_GET_DIRECTION_FROM_PED_TO_ENTITY", "_GET_DIMENSION_OF_ENTITY_ON_SCREEN"]
confidence: rage.tools estimate low
---
## _GET_DEGREE_OF_PED_FOCUS_ON_ENTITY

```c
// 0xC2C6F549CEA56D14
float _GET_DEGREE_OF_PED_FOCUS_ON_ENTITY(Ped p0, Entity p1, Vector3 p2, BOOL p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Return value

## Research
```json
{
 "rva": "0x04A82D00",
 "calls": 3,
 "arg_cells": 7,
 "return_cells": 1,
 "evidence": "LOW: 0..1 score from camera distance (range 54/84 with a ped tag) and angle to the entity or coords within a ~30 deg cone; flag requires weapon 0xD17E2826. gamemodes keeps the best entity beside INPUT_..._STUDY_BINOCULARS. Window GetDef.. < x < GetDisp.."
}
```
