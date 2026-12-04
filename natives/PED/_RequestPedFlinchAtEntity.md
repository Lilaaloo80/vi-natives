---
ns: PED
aliases: ["_REQUEST_GESTURE_TOWARDS_ENTITY", "_REQUEST_PED_REACTION_TO_ENTITY"]
confidence: rage.tools iter2-medium
---
## _REQUEST_PED_FLINCH_AT_ENTITY

```c
// 0x13CB5954F167AFCE
void _REQUEST_PED_FLINCH_AT_ENTITY(Ped p0, Hash p1, Entity p2, float p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x04BD4830",
 "calls": 2,
 "arg_cells": 6,
 "return_cells": 0,
 "evidence": "Heading ped->target (atan2, degrees) plus offset into ped blackboard (keys 0xAB6645AA hash, 0x61707FA6 float) then kicks +0x1fd0, the path of _TRIGGER_PED_FLINCH_AT_COORD/_TOGGLE_PLAYER_PED_FLINCH; nieauthored passes 0x551FFE92, -90"
}
```
