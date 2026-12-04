---
ns: ANIMSCRIPT
aliases: ["_GET_PED_SPEED"]
confidence: rage.tools estimate low
---
## _ANIMSCRIPT_GET_TARGET_MOVE_BLEND_RATIO

```c
// 0xB89853B7B9903B39
float _ANIMSCRIPT_GET_TARGET_MOVE_BLEND_RATIO(Any* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03182840",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: ped (class 0x60000, as IS_PED_MALE) comp 0x32 float +0x5a8; animscript tests <1.0 before breath phase. Code refutes peer's VEHICLE_WHEEL_SPEED; GetPed* cannot follow 0xFE9A, so noun moved to sort before GET_VEHICLE_WHEEL_RADIUS."
}
```
