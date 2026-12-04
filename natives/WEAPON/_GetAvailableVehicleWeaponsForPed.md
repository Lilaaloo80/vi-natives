---
ns: WEAPON
aliases: ["_GET_ATTACHED_VEHICLE_WEAPONS"]
confidence: rage.tools exe-ghidra-medium
---
## _GET_AVAILABLE_VEHICLE_WEAPONS_FOR_PED

```c
// 0x7F0389929C8724FE
BOOL _GET_AVAILABLE_VEHICLE_WEAPONS_FOR_PED(Vehicle p0, Ped p1, Any* outWeapons);
```

## Parameters
* **p0**:
* **p1**:
* **outWeapons**:

## Return value

## Research
```json
{
 "rva": "0x04A81E70",
 "calls": 3,
 "arg_cells": 5,
 "return_cells": 1,
 "evidence": "Finds the ped's seat in the vehicle (144eb3780 component), checks the seat controls weapons, then lists the vehicle weapons component's (shared with SET_VEHICLE_WEAPON_AIM_AT_COORD) weapons for that seat into the out array; scripts call it after DOES_VEHICLE_HAVE_WEAPONS."
}
```
