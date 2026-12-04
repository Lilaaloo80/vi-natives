---
ns: VEHICLE
confidence: rage.tools estimate low
---
## _SET_VEHICLE_ALLOW_SCRIPTED_INPUT

```c
// 0x94B68849B4AE98AD
void _SET_VEHICLE_ALLOW_SCRIPTED_INPUT(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A91D20",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: looks up the digger-arm part by the hash _SET_VEHICLE_DIGGER_ARM_POSITION uses, needs the control-input component and part byte +0x18==1, then writes control input 0xC6CCCBBC = bool. One caller between joint-limit calls."
}
```
