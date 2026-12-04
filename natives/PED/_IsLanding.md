---
ns: PED
confidence: rage.tools iter2-stub
---
## _IS_LANDING

```c
// 0x4B0F7F64F0F68A14
BOOL _IS_LANDING(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BCF950",
 "calls": 40,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Stub: resolves the ped and always returns 0. Bank scripts use it as the last airborne test after _IS_PED_INSIDE_VEHICLE_OF_TYPE, IS_PED_FALLING and GET_PED_PARACHUTE_STATE. Window IS_INSTANTLY_FILL..IS_LOOK_INVERTED."
}
```
