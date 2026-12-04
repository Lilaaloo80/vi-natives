---
ns: VEHICLE
aliases: ["_SET_VEHICLE_CONTROL_RESPONSE_SCALE", "_SET_VEHICLE_CHEAT_POWER_INCREASE"]
confidence: rage.tools iter1-official
---
## SET_VEHICLE_CHEAT_POWER_INCREASE

```c
// 0xAD41E5E73182066B
void SET_VEHICLE_CHEAT_POWER_INCREASE(Vehicle p0, float value);
```

## Parameters
* **p0**:
* **value**:

## Research
```json
{
 "rva": "0x04A92630",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04A92630 (3/0): resolves Vehicle dynamics comp, reads +0x78 block via 0x14515da50, updates float 0 (+0x40) and marks dirty +0x61=1 via 0x1410488a0. moneykidnap.cs passes 0.5f on a damaged car after _SET_CUSTOM_VEHICLE_SPEED_MULTIPLIERS(0.66f); matches GTA5 native."
}
```
