---
ns: LAW
aliases: ["_BLOCK_LAW_RESPONSE_FOR_PED"]
confidence: rage.tools iter1-stub
---
## _BLOCK_LAW_RESPONSE_FOR_ENTITY

```c
// 0x21066F23131802B8
BOOL _BLOCK_LAW_RESPONSE_FOR_ENTITY(Entity p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03E82CB0",
 "calls": 115,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "0x03E82CB0 stub writes 0 to return and ignores all 3 arg cells; 115 calls pass (ped/vehicle,1) beside _SET_MISSION_ENTITY_BEHAVIOUR and vehicle setup; sits in LAW bracket ARE_WITNESSES_ACTIVE..CLEAR_AREA before _BLOCK_PED_CRIME_TYPE; not CAN_PED_HEAR_PLAYER"
}
```
