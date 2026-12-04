---
ns: VEHICLE
aliases: ["_SET_EMERGENCY_LIGHTS_STATE"]
confidence: rage.tools exe-ghidra-medium
---
## _SET_EMERGENCY_VEHICLE_SIREN_STATE

```c
// 0x23E82748BCEE97B8
void _SET_EMERGENCY_VEHICLE_SIREN_STATE(Vehicle p0, int state, int mode, int time);
```

## Parameters
* **p0**:
* **state**:
* **mode**:
* **time**:

## Research
```json
{
 "rva": "0x04A8F360",
 "calls": 15,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "(vehicle, state<6, mode<3, time): siren component (IS_VEHICLE_SIREN_ON-shared) stores state in +0x60 bits 3..5 and plays the per-state hash from a table; scripts call (veh,5,0,0) right after SET_VEHICLE_HAS_MUTED_SIRENS(veh,0), (veh,4,2,2000) on cop cars."
}
```
