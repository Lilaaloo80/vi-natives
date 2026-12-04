---
ns: VEHICLE
aliases: ["_GET_HAS_VEHICLE_STATE_TYPE", "_GET_HEADLIGHT_STATE_OF_VEHICLE"]
confidence: rage.tools iter2-medium
---
## _GET_HEADLIGHT_STATE

```c
// 0x869C1F4818C690F1
int _GET_HEADLIGHT_STATE(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A83380",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Vehicle lights comp (shared with IS_VEHICLE_SIREN_ON) returns +0x60 & 7, 1 when no vehicle: the bits _SET_HEADLIGHT_STATE writes, so its getter twin. keysmodshoptutorial proceeds on 0 or 2. Sorts _GET_HAS_PED_GOT_WEAPON < x < GET_HELI_MAIN_ROTOR_HEALTH."
}
```
